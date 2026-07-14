# homelab-iac

Ansible-driven, git-versioned deployment of the netns-VPN-jail homelab
(thurgadin / convoker / svc-download / svc-media). This is the automation
layer over the `homelab-vpn-bundle` design — same architecture, same gates,
now runnable as one command with a check-back-later ntfy ping.

Run everything from the MBP. It talks to the PVE **API** (token) for VM
lifecycle and **SSH** for in-guest config. cloud-init stays minimal (identity
+ packages); Ansible owns everything after first boot, so day-two changes and
drift checks use the same code.

## What is and isn't automated

| Phase (DEPLOY.md)            | Here?  | Why |
|------------------------------|--------|-----|
| 1 TrueNAS storage            | **No** | One-time; the encryption reboot test you *want* to witness. Do it by hand. |
| 2 PVE host prep (RAM, order) | Partly | Snippet content + boot order are one-liners in DEPLOY; do those once. |
| 3/5 VM creation              | Yes    | `pve_vm` role via the API |
| 4 Jail + stack               | Yes    | `svc_download` role, gates as assertions |
| 6 Media stack                | Yes    | `svc_media` role (access layer left manual — needs interactive `tailscale up`) |
| 7 App wiring                 | No     | Clicking through SAB/Prowlarr/arr/Jellyseerr UIs |
| 9 Backups/ntfy               | No     | One-time setup |

Mullvad key generation is manual by nature.

## One-time setup

```bash
# 0. control node deps (MBP)
pip install "proxmoxer>=2.0" requests
ansible-galaxy collection install -r requirements.yml

# 1. PVE API token (on thurgadin, once)
pveum user add automation@pve
pveum aclmod / -user automation@pve -role PVEVMAdmin
pveum user token add automation@pve ansible --privsep 0   # copy the secret

# 2. secrets
cp inventory/group_vars/all_vault.yml.example inventory/group_vars/all_vault.yml
$EDITOR inventory/group_vars/all_vault.yml      # token secret + Mullvad fields
ansible-vault encrypt inventory/group_vars/all_vault.yml

# 3. your public SSH key
$EDITOR inventory/group_vars/all.yml            # set admin_ssh_pubkey

# 4. confirm you can reach PVE root over SSH (image fetch/snippet render use it)
ssh root@192.168.1.10 true
```

## Deploy

```bash
ansible-playbook site.yml --ask-vault-pass
```

Or via the Makefile (see `make help` for all targets):

```bash
make deps          # one-time: collections + python libs
make preflight     # syntax + inventory + ping, before a real run
make deploy        # full unattended deploy + ntfy
make check         # dry-run with diff (drift detection)
make verify        # gate assertions only + ntfy
make dl            # just svc-download   (ARGS="--tags jail" etc.)
make media         # just svc-media
make vault-edit    # edit the encrypted secrets
```

Every target prompts for the vault password once. To run non-interactively
(required for the nightly timer): `echo 'pass' > .vault_pass && chmod 600
.vault_pass`, then add `USE_VAULT_FILE=1` to any target. `.vault_pass` is
gitignored. Pass extra ansible flags with `ARGS=`, e.g.
`make deploy ARGS="--limit svc-download --tags jail,verify"`.

Provisions both VMs, waits for cloud-init, builds the jail (gates block real
traffic until leak tests pass), starts the media stack, and pushes a green or
red ntfy at the end. Walk away; the phone tells you.

## Nightly health check (systemd timer)

`contrib/` ships a timer that runs the gate assertions nightly and only pings
you on failure — the green "all OK" ntfy is suppressed so a passing night is
silent. It also skips the fail-closed KILL test (`--skip-tags killtest`) so it
never interrupts in-flight downloads; run that one manually with
`make verify` when you want the full check.

Install on an always-on box that has the repo + vault password (your MBP or a
small LAN host — **not** the PVE host):

```bash
sudo cp -r homelab-iac /opt/homelab-iac        # or clone there
cd /opt/homelab-iac
echo 'YOUR_VAULT_PASS' > .vault_pass && chmod 600 .vault_pass
sudo cp contrib/systemd/homelab-verify.* /etc/systemd/system/
# edit User= and paths in the .service to match your box
sudo systemctl daemon-reload
sudo systemctl enable --now homelab-verify.timer
systemctl list-timers homelab-verify.timer     # confirm next run
```

A failing gate fires an urgent ntfy (from the playbook's rescue block) and
marks the unit failed, so `systemctl --failed` catches it too. Test the wiring
any time with `sudo systemctl start homelab-verify.service` then
`journalctl -u homelab-verify.service -e`.

## Slices & drift

```bash
# resume just the jail on svc-download
ansible-playbook site.yml --limit svc-download --tags jail,verify --ask-vault-pass

# what would change? (day-two drift)
ansible-playbook site.yml --check --diff --ask-vault-pass

# gates only, e.g. from cron on the MBP
ansible-playbook verify.yml --tags verify --ask-vault-pass

# gates only, skipping the disruptive fail-closed kill test
ansible-playbook verify.yml --tags verify --skip-tags killtest --ask-vault-pass
```

Tags on the svc_download role: `files secrets nfs jail containers verify`,
plus `killtest` on the one fail-closed test that stops/starts the jail.

## Gotchas carried over from the bundle

- **host-backstop.nft input chain is default-drop.** The role asserts
  `LAN_ADMIN` covers 192.168.1.0/24 before enabling nftables, so Ansible's
  own SSH survives — but if you tighten `LAN_ADMIN`, update it in
  `roles/svc_download/files/host-backstop.nft` first or you'll lock the run
  (and yourself) out. Recovery is still `qm terminal 131` → `nft flush ruleset`.
- **peer.conf is wg(8) syntax** — the template emits only Interface/Peer;
  Address is WG_ADDR in vpn-netns.env, DNS in /etc/netns/vpn/resolv.conf.
- **RomM needs romm.env** placed at `/opt/homelab/appdata/romm/romm.env`
  before it starts; the role fails loudly if it's missing rather than
  starting a broken container.
- **PVE self-signed cert**: if you haven't put a trusted cert on :8006, set
  `pve_validate_certs: false` (default in group_vars/pve.yml).

## What this doesn't give you that Terraform would

Declarative VM *state* with a plan/apply/destroy lifecycle and a state file.
For two VMs on one node that's not worth the ceremony — `proxmox_kvm` is
idempotent enough (won't recreate an existing VMID), and `--check` covers
drift on the config side. If you later want true declarative infra, the
`bpg/proxmox` provider is the maintained choice; this repo's roles would
still do the in-guest half.
