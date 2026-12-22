<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/header-dark.svg">
  <img src="docs/assets/header.svg" alt="ansible-server-baseline" width="100%">
</picture>

[![ci](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/pavantrivedi/ansible-server-baseline)](https://github.com/pavantrivedi/ansible-server-baseline/releases)
![license](https://img.shields.io/badge/license-MIT-blue)

Ansible roles that take a fresh Ubuntu or Debian server to a **secure, monitored baseline**: patched,
time-synchronised, key-only SSH, a default-deny firewall, brute-force protection and a metrics endpoint.

The design goal is that it is **safe to run on a machine you only have SSH access to**. It refuses to lock
you out, validates SSH changes before they apply, and is idempotent, so running it twice changes nothing.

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

- **Lock-out guards.** Before disabling password login, `ssh_hardening` checks that the account Ansible
  connects with has an authorized key. It also refuses to block root while Ansible is connecting as root.
- **Validate, then apply.** The sshd drop-in is checked with `sshd -t`. If validation fails, the drop-in is
  removed again, so a typo cannot leave sshd unable to start.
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

## What CI proves

| Job | Check |
| --- | --- |
| `lint` | `yamllint`, `ansible-lint` on the strict **production** profile, and a syntax check |
| `converge` | Runs the whole playbook on a real Ubuntu 24.04 machine |
| `converge` | **Runs it a second time and fails unless nothing changed** (idempotence) |
| `converge` | Confirms the result: sshd rejects passwords and root, `ufw` is active and denying, the fail2ban jail is up, node_exporter answers |

## Honest limits

- Tested on Ubuntu 24.04 in CI. Ubuntu 22.04 and Debian 12 are declared in the role metadata but not run in CI.
- This is a baseline, not a compliance benchmark. It does not claim CIS or STIG conformance.
- It does not manage users, SSH keys, or secrets. Bring your own, and use Ansible Vault or an external
  secret store for anything sensitive.
- CI exercises one machine. A multi-host Molecule scenario would be the next step.

## Contributing

Issues and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) lists the checks to run
locally, [SECURITY.md](SECURITY.md) explains how to report a vulnerability privately, and
[CHANGELOG.md](CHANGELOG.md) records what changed in each release.

## License

MIT
