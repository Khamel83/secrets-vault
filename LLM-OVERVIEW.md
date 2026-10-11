# LLM-OVERVIEW — secrets-vault
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

**Deprecated secrets vault repository.** This repo has been consolidated into [oneshot](https://github.com/Khamel83/oneshot) and is no longer actively maintained. The README explicitly marks it as deprecated and directs users to archive it. The repo previously served as a centralized secrets store for a homelab environment, containing SOPS-encrypted environment and YAML secrets files, a homelab project contract, and Claude Code skills (now migrated to oneshot).

**Retired history:** The repo once contained 22+ native Claude Code skills, a `push-to-cloud` skill for OCI-Dev deployment, a `supabase-keepalive` workflow, and a `BUILD_WITH_SKILLS` orchestration algorithm. All of these have been moved to the oneshot repo and should not be described as active here.

## Machine & Host Ownership

No multi-host information is available. The `homelab.yaml` project contract specifies `runtime.production.host: unknown` and `managed_by: unknown`, with `monitoring.state: standby`. No status probe output was available to confirm active deployment targets.

## What is actually built

This is a **secrets storage repository**, not an application. It contains no source code, no API routes, no database tables, and no running services. The actual contents are:

**Encrypted secrets files (SOPS-encrypted):**
- `homelab-secrets.env.encrypted` — encrypted environment variables for homelab services
- `homelab-secrets.yaml.encrypted` — encrypted YAML secrets for homelab
- `homelab.env.encrypted` — encrypted environment file
- `secrets.env.encrypted` — encrypted environment file
- `secrets.yaml` — plaintext YAML secrets (unencrypted)

**Project contract:**
- `homelab.yaml` — Homelab project manifest (schema: `homelab.project/v1`). Defines project metadata (id: secrets-vault, kind: service, lifecycle: development, owner: homelab), monitoring state (standby), runtime config (production host unknown), health checks (none), observability (event sink: homelab-api:/observations, evidence policy: sanitized), and secrets broker consumer (secrets-vault).

**Documentation files:**
- `README.md` — deprecation notice and migration pointer to oneshot
- `CLAUDE.md` — global Claude Code config (added in commit 6a4cc9d)
- `CONTEXT.md` — project context documentation
- `HOW.md` — operational how-to documentation
- `SKILLS.md` — skills catalog (v2.0, 19 skills; now migrated to oneshot)

**Dependencies:** SOPS for encryption (evidenced by commit `7334a7e` "consolidate oci-dev secrets with SOPS encryption"). No other runtime dependencies are present.

## Canonical entry points

- `README.md` — primary entry point; contains deprecation notice and migration instructions to oneshot
- `homelab.yaml` — project contract defining the repo's role in the homelab ecosystem
- `CLAUDE.md` — Claude Code configuration (global)
- `CONTEXT.md` — project context for AI agents
- `HOW.md` — operational procedures
- `SKILLS.md` — skills catalog (historical; skills now live in oneshot)
- Encrypted secrets files — consumed by the homelab secrets broker (secrets-vault)

<!-- janitor:brief-provenance
{"body_sha256": "0aef7b1fd7d43f3f3786d757049b2e714bcfc9d1549cf1991ab4cfea60f9a95d", "default_branch": "main", "generated_at": "2026-10-04T13:14:15+00:00", "input_dirty": false, "input_hashes": {"README.md": "da2a53b66a8f52b27435017a8fa9fc75a694bf8c4524ba564cbc8134abe4d1a6", "homelab.yaml": "85a161f45b0cd885ccc1702f28684a252bb73659f3b0718281895c645ecb1013"}, "lifecycle": "archived", "observed_default_branch_sha": "b97a0e4f62507c4095aca0d73d2c9fc4deeb49d5", "origin_repository": "Khamel83/secrets-vault", "prompt_sha256": "07ffbf20b8a9c41478c4088f334e1a7672205e2e2a291af9e95f65bdf0819980", "repository": "Khamel83/secrets-vault", "repository_id": "R_kgDOQfe8dA", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T13:13:39+00:00", "source_sha": "03e6ae397d359d654959e23a2d2064d22ae885a1", "source_status": "local_commit", "visibility": "public"}
-->
