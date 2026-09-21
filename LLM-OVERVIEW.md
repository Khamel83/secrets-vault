# LLM-OVERVIEW — secrets-vault
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A deprecated homelab configuration and credential repository (`schema: homelab.project/v1`, project ID `secrets-vault`). Historically utilized for SOPS-encrypted secrets management, homelab credential storage, and Claude Code agent skill orchestration. Per `README.md` and commit `078be12`, the repository is officially deprecated and its contents (skills, secrets, and documentation) have been consolidated into `oneshot` (`https://github.com/Khamel83/oneshot`) pending repository archiving.

## Machine & Host Ownership
Per `homelab.yaml`, the production runtime host is `unknown` (managed by `unknown`, system unit `secrets-vault`), and there is no multi-host information available.

## What is actually built
There are no executable application runtimes, compiled binaries, active API endpoints, backend services, or database schemas in this repository. The codebase consists entirely of configuration specifications, documentation, and encrypted credential payloads:
- **Homelab Contract (`homelab.yaml`)**: Conforms to schema `homelab.project/v1`. Defines project `secrets-vault` as a `service` with `lifecycle: development` under owner `homelab`. Specifies `monitoring.state: standby`, zero active health checks (`checks: []`) reporting via `homelab-api`, sanitized observation event emission directed to `homelab-api:/observations`, and secret consumer broker identity `secrets-vault`.
- **Encrypted Secret & Environment Bundles**: SOPS-encrypted files including `secrets.yaml`, `secrets.env.encrypted`, `homelab.env.encrypted`, `homelab-secrets.env.encrypted`, and `homelab-secrets.yaml.encrypted` containing homelab service credentials and cloud infrastructure variables.
- **Agent Orchestration & Protocol Files**: `CLAUDE.md`, `CONTEXT.md`, `HOW.md`, and `SKILLS.md` documenting agent workflows, context structures, and legacy Claude Code skill definitions prior to their migration to `oneshot/.claude/skills/`.

## Canonical entry points
- `README.md`: Primary entry documentation defining repository deprecation status and migration path mappings into `oneshot`.
- `homelab.yaml`: Project specification contract defining service metadata, runtime unit, observability sinks, and health check configurations.
- `CLAUDE.md`: Global agent instructions and execution configuration.
- `SKILLS.md`: Skill catalogue and orchestration reference.
- `secrets.yaml` & `*.encrypted`: Static encrypted data payloads for homelab secrets.
