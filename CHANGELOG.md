# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- `ssh_hardening`: changing `ssh_port` on Ubuntu 22.10 and later (socket-activated sshd) left sshd on the old port while `ufw` opened the new one, a lock-out. The role now reloads systemd and restarts `ssh.socket` when it is in use, restarts sshd before the firewall role runs, and stops the play if sshd does not answer on the configured port.
- `ssh_hardening`: the lock-out guard reads the account lookup from `ansible_facts`, so it keeps working when ansible-core 2.24 stops injecting facts as top-level variables.

### Changed

- CI converges with `ssh.socket` activation on, the lock-out guard on and SSH on port 2222, then proves a key login works on 2222 and nothing listens on 22.
- GitHub Actions are pinned to full commit SHAs, with the version in a comment; Dependabot keeps them current.
- README states exactly what each safety check covers.

### Added

- Header image and Dependabot for GitHub Actions.

### Removed

- The contributing guide, security policy, code of conduct, issue and pull request templates and CODEOWNERS added after 1.0.0. This is a single-maintainer project.

## [1.0.0] - 2026-12-16

First tagged release. See the [release notes](https://github.com/pavantrivedi/ansible-server-baseline/releases/tag/v1.0.0).

[Unreleased]: https://github.com/pavantrivedi/ansible-server-baseline/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/pavantrivedi/ansible-server-baseline/releases/tag/v1.0.0
