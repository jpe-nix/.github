# jpe-nix

Composable Nix flakes and modules for development environments, agent tools,
macOS, and NixOS.

Documentation: [docs.jacobpevans.com](https://docs.jacobpevans.com).

<!-- org-index:start -->

## Groups

Every repository, state, deployment, secret, dashboard, alert and page belongs to exactly one of these groups.
The list has [one source](https://github.com/jpe-ansible/homelab-contracts/blob/v5/schemas/groups-v1.json).

| Group | What belongs to it | Here |
| --- | --- | --- |
| [Proxmox](https://github.com/topics/group-proxmox) | Proxmox nodes, their hardware, guest images and templates, and remote consoles | 1 |
| [Networking](https://github.com/topics/group-networking) | Switches, access points, routing, name service, web entrances and mail relay | 0 |
| [Security](https://github.com/topics/group-security) | The secret store, sign-in, certificates, and who may read or change what | 0 |
| [Database](https://github.com/topics/group-database) | Shared database clusters, key-value stores and vector stores | 0 |
| [Storage](https://github.com/topics/group-storage) | Pools and drives, object storage, backup servers and archives | 0 |
| [CI/CD](https://github.com/topics/group-cicd) | GitHub settings, shared workflows, runners, deployment tools, registries and caches | 1 |
| [Observability](https://github.com/topics/group-observability) | Logs, metrics, traces, alerts, status pages and dashboards | 0 |
| [Productivity](https://github.com/topics/group-productivity) | Apps that track work, incidents and things, home pages and notifications | 0 |
| [LLM](https://github.com/topics/group-llm) | What runs a language model or leads to one: serving, router, gateways, chat, evals | 1 |
| [Hermes](https://github.com/topics/group-hermes) | Hermes agents, their web page and their memory | 1 |
| [Agents](https://github.com/topics/group-agents) | Coding agents, their sandboxes, instructions, skills and plugins | 2 |
| [Automation](https://github.com/topics/group-automation) | Workflow builders such as n8n, and what reads documents and web pages for them | 0 |
| [Media](https://github.com/topics/group-media) | Film, music, books and photos | 0 |
| [Smart home](https://github.com/topics/group-smarthome) | Home automation, voice, lights and printing | 0 |
| [Business](https://github.com/topics/group-business) | Apps that run a business, such as customer records and trading | 0 |
| [Workstation](https://github.com/topics/group-workstation) | Macs, Windows desktops and their Nix configuration | 13 |

## Repositories

### Proxmox

- [nix-pxe-bootstrap](https://github.com/jpe-nix/nix-pxe-bootstrap): NixOS flake: automates network boot and Proxmox setup for unattended Raspberry Pi
  installations. (topics: bare-metal, netboot, nix, nixos, provisioning, proxmox, virtualization)

### CI/CD

- [.github](https://github.com/jpe-nix/.github): Organization profile and community defaults for reusable Nix configuration projects. (topics: ci-cd, cicd,
  community, community-health-files, devops, nix, nix-flakes, organization-defaults)

### LLM

- [nixos-ai](https://github.com/jpe-nix/nixos-ai): NixOS configurations for AI workloads, including LLM inference and model serving. (topics: ai, cuda, llm,
  llm-inference, model-serving, nix, nixos, rocm)

### Hermes

- [nix-hermes](https://github.com/jpe-nix/nix-hermes): Packages Nix-built skills and persona files for the Hermes autonomous agent. (topics: agent-skills,
  ai-agents, llm, nix, nix-flakes, python)

### Agents

- [agent-skills](https://github.com/jpe-nix/agent-skills): Agent skills for Nix, nix-darwin and Home Manager configuration, for Claude Code and Codex.
  (topics: agent-skills, agents, ai-agents, claude-code, codex, home-manager, nix, nix-darwin)
- [nix-agent-sandbox](https://github.com/jpe-nix/nix-agent-sandbox): Nix-built OCI runtime: provides controlled isolation for autonomous coding agents.
  (topics: agents, ai-agents, containers, nix, sandbox, security)

### Workstation

- [jpe-nix-inputs-pins](https://github.com/jpe-nix/jpe-nix-inputs-pins): Inputs-only flake that pins tested nixpkgs, home-manager and nix-darwin revisions
  (topics: dotfiles, flake, macos, nix, nixpkgs, pins)
- [nix-agy](https://github.com/jpe-nix/nix-agy): Nix module: configures Antigravity CLI with interactive and autonomous profiles. (topics: ai-agents,
  antigravity, configuration-management, dotfiles, home-manager, macos, nix, nix-flakes)
- [nix-ai](https://github.com/jpe-nix/nix-ai): Your AI coding toolkit, declared in Nix — Claude, Gemini, Copilot, 15+ MCP servers, one flake (topics: ai,
  ai-tools, claude, claude-code, copilot, dotfiles, gemini, home-manager, macos, mcp-server, nix, nix-flakes, ollama)
- [nix-ai-open-harness](https://github.com/jpe-nix/nix-ai-open-harness): Declarative Nix harness: configures local LLM fallbacks for open AI coding agents.
  (topics: ai, ai-agents, developer-tools, dotfiles, local-llm, macos, nix, nix-flakes)
- [nix-claude-code](https://github.com/jpe-nix/nix-claude-code): Declarative Claude Code in Nix — plugins, marketplaces, skills, hooks, MCP, and permissions
  as composable home-manager modules. Reproducible on macOS and Linux. (topics: agents, ai, ai-cli, anthropic, claude-code, declarative, dotfiles,
  flake-parts, home-manager, home-manager-module, macos, mcp, nix, nix-darwin, nix-flake, nix-flakes, reproducible, skills)
- [nix-codex](https://github.com/jpe-nix/nix-codex): Nix module: configures Codex CLI with interactive and autonomous profiles. (topics: ai-agents, codex-cli,
  dotfiles, home-manager, macos, nix, nix-flakes)
- [nix-darwin](https://github.com/jpe-nix/nix-darwin): Flakes-based nix-darwin config for macOS — system packages, networking, security, and home-manager
  orchestration via Nix (topics: darwin, declarative, dotfiles, home-manager, infrastructure-as-code, macos, macos-configuration, nix, nix-darwin, nix-flakes,
  reproducible)
- [nix-devenv](https://github.com/jpe-nix/nix-devenv): Reusable dev shells in Nix — Terraform, Ansible, Kubernetes, AI/ML, and more, one nix develop away
  (topics: declarative, developer-tools, development-environment, devenv, direnv, dotfiles, flake-templates, macos, nix, nix-develop, nix-flakes,
  reproducible)
- [nix-herdr](https://github.com/jpe-nix/nix-herdr): Declarative Nix packages and modules for the Herdr terminal workspace manager and its optional
  components. (topics: agent-integrations, collie, dotfiles, herdr, home-manager, macos, nix, nix-darwin, nix-flakes, nixos)
- [nix-home](https://github.com/jpe-nix/nix-home): Cross-platform dev environment in Nix — git, zsh, VS Code, tmux, declared once, reproduced everywhere
  (topics: cross-platform, developer-tools, dotfiles, git-config, home-manager, macos, nix, nix-flakes, tmux, vscode, zsh)
- [nix-openwhispr](https://github.com/jpe-nix/nix-openwhispr): Reproducible Nix packaging and Home Manager, NixOS and nix-darwin modules for OpenWhispr
  (topics: dotfiles, home-manager, macos, nix, nix-flake, openwhispr)
- [nix-pi](https://github.com/jpe-nix/nix-pi): Reference Nix flake template and Home Manager options for the pi coding agent (topics: ai, dotfiles,
  home-manager, macos, nix, nix-flakes, pi-coding-agent)
- [nix-sheprd](https://github.com/jpe-nix/nix-sheprd): Declarative Nix packages and modules for Sheprd, a desktop client for Herdr terminal servers. (topics:
  dotfiles, home-manager, macos, nix, nix-darwin, nix-flakes, sheprd)

## Archived repositories (0)

No archived repositories.

<!-- org-index:end -->
