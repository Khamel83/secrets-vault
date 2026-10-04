# LLM-OVERVIEW — secrets-vault
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`secrets-vault` is a deprecated homelab configuration and credentials repository formally defined under schema `homelab.project/v1` (lifecycle: `development`, monitoring state: `standby`, owner: `homelab`). The repository historically housed SOPS-encrypted secrets, homelab service credentials, and native agent orchestration skills. As recorded in `README.md` and commit history (`078be12`, `d369b9c`), active development and assets have been consolidated into `oneshot` (https://github.com/Khamel83/oneshot), with skills moved to `oneshot/.claude/skills/`, secrets to `oneshot/secrets/`, and documentation to `oneshot/README.md`. The repository is designated for archiving in GitHub.

## Machine & Host Ownership
There is no multi-host information available; `homelab.yaml` lists production host and management as `unknown` (systemd unit: `secrets-vault`), and the live status probe is disabled.

## What is actually built
The repository contains declarative service contracts, encrypted credential payloads, and agent interaction configurations without active compiled or interpreted runtime application code:
- **Project Contract (`homelab.yaml`)**: Conforms to `homelab.project/v1`.
  - **Service Specification**: ID `secrets-vault`, name `Secrets Vault`, kind `service`, lifecycle `development`.
  - **Monitoring & Health**: Monitoring state is `standby`. Health check source configured as `homelab-api` with zero active probes (`checks: []`).
  - **Observability**: Event sink configured to `homelab-api:/observations` under a `sanitized` evidence policy.
  - **Dependencies**: Declares no external system requirements (`dependencies.required: []`, `dependencies.optional: []`).
  - **Secrets Integration**: Configured as broker consumer `secrets-vault` with no upstream references (`references: []`).
  - **Operations**: Empty repair registry (`repair_ids: []`); references operational documentation at `docs/OPERATIONS.md`.
- **Encrypted Credential Stores**:
  - Encrypted environment variables: `homelab-secrets.env.encrypted`, `homelab.env.encrypted`, and `secrets.env.encrypted`.
  - Encrypted YAML data: `homelab-secrets.yaml.encrypted` (SOPS-encrypted per commit `7334a7e`).
  - Unencrypted/local YAML configuration: `secrets.yaml`.
- **Agent Governance & Context Subsystems**:
  - `README.md`: Root deprecation notice and redirection to the `oneshot` repository.
  - `CLAUDE.md`: Global model interaction configuration.
  - `CONTEXT.md`: Operational and architectural context baseline.
  - `HOW.md`: Repository procedural documentation.
  - `SKILLS.md`: Historical Claude Code skill catalog (relocated to `oneshot/.claude/skills/`).

## Canonical entry points
- **Service Contract**: `homelab.yaml` — Canonical homelab declarative contract defining identity, monitoring, observability sinks, and documentation paths.
- **Deprecation Target**: `README.md` — Primary entry point redirecting users and agents to the consolidated repository at `https://github.com/Khamel83/oneshot`.
- **Agent Configuration Files**: `CLAUDE.md`, `CONTEXT.md`, `HOW.md`, and `SKILLS.md` — Instruction and operational contexts for AI agents operating within the repository.
- **Contract Operations Target**: `docs/OPERATIONS.md` — Contractually specified operations manual referenced by `homelab.yaml` (`docs.operations`).
- **Secrets Payloads**: `secrets.yaml`, `secrets.env.encrypted`, `homelab.env.encrypted`, `homelab-secrets.env.encrypted`, and `homelab-secrets.yaml.encrypted` — Credential artifacts consumed by deployment automation.
