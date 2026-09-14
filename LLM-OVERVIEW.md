# LLM-OVERVIEW — secrets-vault
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`secrets-vault` is a deprecated secret storage and service definition repository that has been consolidated into the `oneshot` repository (`https://github.com/Khamel83/oneshot`). Its skills have been relocated to `oneshot/.claude/skills/` and secrets moved to `oneshot/secrets/`. The repository remains in standby status containing historical encrypted secret files and homelab metadata pending repository archival.

## Machine & Host Ownership
According to `homelab.yaml`, production runtime host is `unknown`, `managed_by` is `unknown`, and the systemd unit is configured as `secrets-vault`. Monitoring state is set to `standby`. No active multi-host deployment information is available.

## What is actually built
* **Homelab Project Contract (`homelab.yaml`)**: Defines the project under schema `homelab.project/v1` with ID `secrets-vault`, owned by `homelab`, with observability pointing to `homelab-api:/observations` under a `sanitized` evidence policy.
* **Encrypted Secret Stores**: Encrypted environment and YAML payload files including `homelab-secrets.env.encrypted`, `homelab-secrets.yaml.encrypted`, `homelab.env.encrypted`, `secrets.env.encrypted`, and `secrets.yaml`.
* **Repository Configurations & Docs**: Contains top-level agent instructions and legacy context files (`CLAUDE.md`, `CONTEXT.md`, `HOW.md`, `SKILLS.md`, and `README.md`).

## Canonical entry points
* `README.md`: Deprecation notice pointing to consolidated assets in `oneshot`.
* `homelab.yaml`: Homelab project contract (`homelab.project/v1`).
* `CLAUDE.md`: Repository-level AI assistant guidelines and environment context.
* `SKILLS.md`: Legacy skill inventory prior to migration to `oneshot`.
* `secrets.yaml` / `*.encrypted`: Encrypted secrets storage artifacts.
