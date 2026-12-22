<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/header-dark.svg">
  <img src="docs/assets/header.svg" alt="ansible-server-baseline" width="100%">
</picture>

[![ci](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/pavantrivedi/ansible-server-baseline)](https://github.com/pavantrivedi/ansible-server-baseline/releases)
![license](https://img.shields.io/badge/license-MIT-blue)

Ansible roles that take a fresh Ubuntu or Debian server to a **secure, monitored baseline**: patched,
time-synchronised, key-only SSH, a default-deny firewall, brute-force protection and a metrics endpoint.

It is written to be run against a machine you can only reach over SSH. It checks that the account Ansible
uses has an authorized key before it turns passwords off, validates the sshd configuration before restarting
sshd, confirms sshd answers on the configured port before it touches the firewall, and opens that port before
it enables the firewall. [Safety built in](#safety-built-in) says what each check covers and what it does not.
It is idempotent: CI runs it twice and fails if the second run changes anything.

## What it does

| Role | Result |
| --- | --- |
| `common` | Baseline packages, chrony time sync, automatic security updates, kernel hardening via sysctl |
| `ssh_hardening` | Key-only login, no root login, limited auth attempts, no forwarding, validated config |
| `ufw` | Default-deny incoming, rate-limited SSH, extra rules from a variable |
| `fail2ban` | sshd jail on the systemd journal, with an allow-list so you cannot ban yourself |
| `node_exporter` | Checksum-verified, sandboxed systemd service exposing host metrics for Prometheus |

```mermaid
flowchart LR
    ctl[Control machine<br/>ansible-playbook] -->|SSH| srv
    subgraph srv[Server]
        common --> ssh[ssh_hardening] --> ufw --> f2b[fail2ban] --> ne[node_exporter]
    end
    prom[Prometheus] -->|scrape :9100| ne
```

## Safety built in

- **Lock-out guard.** Before password login is turned off, `ssh_hardening` checks that the account Ansible
  connects with has a non-empty `~/.ssh/authorized_keys`. It checks that the file exists and is not empty,
  not that it holds the key you will log in with. It also refuses to set `PermitRootLogin no` while Ansible
  is connecting as root.
- **Validate, then apply.** The sshd drop-in is checked with `sshd -t`. If validation fails, the drop-in is
  removed again and nothing is restarted, so a typo cannot leave sshd unable to start.
- **The port really moves.** Ubuntu 22.10 and later (24.04 included) start sshd through `ssh.socket`, so the
  socket, not sshd, owns the port, and restarting `ssh.service` after changing `Port` keeps the old one.
  When socket activation is in use, the role runs `systemctl daemon-reload` and restarts `ssh.socket`, so
  Ubuntu's socket generator rebuilds the listener from the sshd configuration.
- **Port check before the firewall.** The sshd restart happens inside the `ssh_hardening` role, and the role
  then waits for an OpenSSH banner on `ssh_port`. If sshd does not answer there, the play stops before `ufw`
  is touched, while the old port still works.
- **Firewall order.** SSH is allowed before the firewall is enabled, so the running session survives.
- **No bans on yourself.** `fail2ban_ignore_ips` is where your own egress addresses go.
- **Verified downloads.** `node_exporter` is checked against a SHA-256 checksum before it is unpacked.
- **Sandboxed service.** The systemd unit drops privileges and filesystem access it does not need.

## Usage

```bash
ansible-galaxy collection install -r requirements.yml -p .collections
cp -r inventories/example inventories/prod        # then edit hosts and group_vars
ansible-playbook -i inventories/prod/hosts.yml site.yml --check --diff   # preview
ansible-playbook -i inventories/prod/hosts.yml site.yml
```

Run one concern at a time with tags: `--tags ssh`, `--tags firewall`, `--tags monitoring`.

Connect as a normal user with sudo. Settings live in each role's `defaults/main.yml`; the ones you usually
override are `ssh_port`, `ufw_extra_rules`, `fail2ban_ignore_ips` and `node_exporter_listen_address`.
Real inventories are git-ignored, so only `inventories/example` is committed.

## Proof of idempotence

<a href="https://github.com/pavantrivedi/ansible-server-baseline/actions/runs/50752152804/job/156611649484">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/ansible-idempotence-dark.png">
  <img src="docs/assets/ansible-idempotence-light.png" alt="CI log excerpt: the first run converges a fresh Ubuntu machine with 19 changes; the second run reports changed=0." width="100%">
</picture>
</a>

The first run changes the machine; the second must change nothing, or CI fails. Click the image for the full log.

## What CI proves

| Job | Check |
| --- | --- |
| `lint` | `yamllint`, `ansible-lint` on the strict **production** profile, and a syntax check |
| `converge` | Runs the whole playbook on a real Ubuntu 24.04 machine with `ssh.socket` activation on, as stock Ubuntu ships, and the lock-out guard on (the runner account gets a key first) |
| `converge` | Moves SSH to port 2222, then logs in with the key on 2222, checks with `ss` that sshd holds 2222 and nothing listens on 22, and that the server offers only public-key login |
| `converge` | **Runs it a second time and fails unless nothing changed** (idempotence) |
| `converge` | Confirms the rest: `sshd -T` shows no passwords, no root and 3 auth tries, `ufw` is active, denying and rate-limiting 2222, the fail2ban jail is up, node_exporter answers |

## Honest limits

- Tested on Ubuntu 24.04 in CI. Ubuntu 22.04 and Debian 12 are declared in the role metadata but not run in CI.
- CI connects to the runner locally, not over SSH, so it proves the end state (key login on the new port), not
  that an SSH session survives the change. Open sessions are kept by systemd (`KillMode=process`).
- The role opens the new SSH port in `ufw` only. Cloud security groups and provider firewalls are yours to open.
- If you set `ssh_hardening_allow_users`, include the account Ansible connects with; the role does not check it.
- On a socket-activated release without Ubuntu's socket generator (22.10 to 23.10), a port change is not applied;
  the port check then stops the play before the firewall changes.
- This is a baseline, not a compliance benchmark. It does not claim CIS or STIG conformance.
- It does not manage users, SSH keys, or secrets. Bring your own, and use Ansible Vault or an external
  secret store for anything sensitive.
- CI exercises one machine. A multi-host Molecule scenario would be the next step.

## Changelog

[CHANGELOG.md](CHANGELOG.md) records what changed in each release.

## License

MIT
