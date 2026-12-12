# jpe-nix ❄️

**Upstream defaults, your choices.** Composable flakes for Home Manager,
nix-darwin, and NixOS.

[![Documentation](https://img.shields.io/badge/docs-docs.jacobpevans.com-4FB3A9?style=flat-square)](https://docs.jacobpevans.com)
[![Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-2F7E78?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)
[![Conventional Commits](https://img.shields.io/badge/commits-Conventional-E06B4A?style=flat-square)](https://www.conventionalcommits.org)

## What lives here

- Platform configurations:
  [`Home Manager`](https://github.com/jpe-nix/nix-home),
  [`nix-darwin`](https://github.com/jpe-nix/nix-darwin), and
  [`NixOS AI`](https://github.com/jpe-nix/nixos-ai).

- Agent tooling: [`Claude Code`](https://github.com/jpe-nix/nix-claude-code),
  [`Codex`](https://github.com/jpe-nix/nix-codex),
  [`Hermes`](https://github.com/jpe-nix/nix-hermes), and
  [`Antigravity`](https://github.com/jpe-nix/nix-agy).

The full table below is regenerated every week from each repository's own
description and topics, so it never goes stale. (It also never takes a day
off.)

<!-- org-index:start -->

## Repositories

### nix

- [nix-agent-sandbox](https://github.com/jpe-nix/nix-agent-sandbox): Nix-built OCI runtime: provides controlled isolation for autonomous coding agents.
- [nix-agy](https://github.com/jpe-nix/nix-agy): Nix module: configures Antigravity CLI with interactive and autonomous profiles.
- [nix-ai-open-harness](https://github.com/jpe-nix/nix-ai-open-harness): Declarative Nix harness: configures local LLM fallbacks for open AI coding agents.
- [nix-codex](https://github.com/jpe-nix/nix-codex): Nix module: configures Codex CLI with interactive and autonomous profiles.
- [nix-hermes](https://github.com/jpe-nix/nix-hermes): Packages Nix-built skills and persona files for the Hermes autonomous agent.
- [nix-pxe-bootstrap](https://github.com/jpe-nix/nix-pxe-bootstrap): NixOS flake: automates network boot and Proxmox setup for unattended Raspberry Pi
  installations.
- [nixos-ai](https://github.com/jpe-nix/nixos-ai): NixOS configurations for AI workloads, including LLM inference and model serving.

### Other

- [jpe-nix-inputs-pins](https://github.com/jpe-nix/jpe-nix-inputs-pins): Inputs-only flake: the soaked nixpkgs, home-manager and nix-darwin pins the jpe-nix
  estate follows
- [nix-ai](https://github.com/jpe-nix/nix-ai): Your AI coding toolkit, declared in Nix — Claude, Gemini, Copilot, 15+ MCP servers, one flake
- [nix-claude-code](https://github.com/jpe-nix/nix-claude-code): Declarative Claude Code in Nix — plugins, marketplaces, skills, hooks, MCP, and permissions
  as composable home-manager modules. Reproducible on macOS and Linux.
- [nix-darwin](https://github.com/jpe-nix/nix-darwin): Flakes-based nix-darwin config for macOS — system packages, networking, security, and home-manager
  orchestration via Nix
- [nix-devenv](https://github.com/jpe-nix/nix-devenv): Reusable dev shells in Nix — Terraform, Ansible, Kubernetes, AI/ML, and more, one nix develop away
- [nix-herdr](https://github.com/jpe-nix/nix-herdr): Declarative Nix packages and modules for the Herdr terminal workspace manager and its optional
  components.
- [nix-home](https://github.com/jpe-nix/nix-home): Cross-platform dev environment in Nix — git, zsh, VS Code, tmux, declared once, reproduced everywhere
- [nix-openwhispr](https://github.com/jpe-nix/nix-openwhispr): Reproducible Nix packaging and Home Manager, NixOS and nix-darwin modules for OpenWhispr
- [nix-pi](https://github.com/jpe-nix/nix-pi): Reference Nix flake template and Home Manager options for the pi coding agent
- [nix-sheprd](https://github.com/jpe-nix/nix-sheprd): Declarative Nix packages and modules for Sheprd, a desktop client for Herdr terminal servers.

### profile

- [.agents](https://github.com/jpe-nix/.agents): Reusable agent skills for projects across the Nix configuration ecosystem.
- [.github](https://github.com/jpe-nix/.github): Organization profile and community defaults for reusable Nix configuration projects.

## Archived repositories (0)

_No archived repositories._ <!-- org-index:end -->

## How to use it

Add a repository as a flake input:

```nix
inputs.<name>.url = "github:jpe-nix/<repo>";
```

Every repository releases with
[release-please](https://github.com/googleapis/release-please). Pin the moving
major tag `v0` to get fixes and features as they land; pin an exact `vX.Y.Z`
tag when you need the same bytes forever.

## Contributing

Issues and pull requests are welcome. Use
[Conventional Commits](https://www.conventionalcommits.org), sign your
commits, and let CI finish before asking for review: every pull request is
linted, tested and reviewed by more than one model before a human signs off.
Found a security problem? Follow
[`SECURITY.md`](https://github.com/JacobPEvans/.github/blob/main/SECURITY.md)
instead of opening an issue.

## The family 👪

| Organization                                                                | What it holds                                                       |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| [JacobPEvans](https://github.com/JacobPEvans)                               | The front door: shared workflows, org defaults, docs. Commit on in. |
| [JacobPEvans-ai](https://github.com/JacobPEvans-ai)                         | AI coding-agent tooling, plugins and evals. The robots' workshop.   |
| [jpe-ansible](https://github.com/jpe-ansible)                               | Ansible collections. Playbooks, not play-by-ear.                    |
| [jpe-opentofu](https://github.com/jpe-opentofu)                             | OpenTofu and Terraform modules and stacks. Plan twice, apply once.  |
| [jpe-nix](https://github.com/jpe-nix)                                       | Composable Nix flakes. Upstream defaults, your choices.             |
| [jpe-splunk](https://github.com/jpe-splunk)                                 | Splunk apps and configuration. A well-organized dump.               |
| [jpe-cribl](https://github.com/jpe-cribl)                                   | Cribl Stream and Edge packs. Nobody gets Cribl'd.                   |
| [jpe-siem-observability](https://github.com/jpe-siem-observability)         | Dashboards, alert rules and wall displays. We watch the watchers.   |
| [jpe-openbao-plugin-secrets](https://github.com/jpe-openbao-plugin-secrets) | OpenBao secrets-engine plugins. Keeping secrets is our Bao-nus.     |

Architecture, decisions and how the pieces connect:
[docs.jacobpevans.com](https://docs.jacobpevans.com).

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository
says otherwise.
