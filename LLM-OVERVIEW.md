<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=9e34af02b1a84b06ada4df8a17dbd7eb26ea69edc9f0c3ca01d2648a4485dd27 managed=a8483fdb1491db0ac97c754ef065d61beb328d1dd912f2e4d84fb14b33b64d51 -->
# LLM-OVERVIEW — secrets-vault
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`secrets-vault` is a deprecated repository originally designed for secrets distribution and agent skill definitions. Per `README.md`, the repository has been consolidated into the `oneshot` project (`https://github.com/Khamel83/oneshot`), with its skills, secrets, and documentation migrated there. According to `homelab.yaml`, it is cataloged as a `service` owned by `homelab` under the `development` lifecycle with monitoring in `standby`.

## Machine & Host Ownership
- **Host**: `unknown` (per `homelab.yaml`)
- **Managed by**: `unknown` (per `homelab.yaml`)
- **Unit**: `secrets-vault`
- **Runtime status**: No live deployment or running production host is confirmed in repository evidence; monitoring is set to `standby`.

## What is actually built
- **Secret Encryption Configuration**: `.sops.yaml` specifies an age recipient (`age1kwu32vl7x3tx7dqphzykcf5cahgm4ejztm865f22fkwe5j6hwalqh0rau8`) for encrypting `.*\.env(\.encrypted)?$` files.
- **Supabase Keep-Alive Workflow**: `.github/workflows/supabase-keepalive.yml` contains a scheduled GitHub Actions job (`0 0 */5 * *` or `workflow_dispatch`) that pings the Supabase REST API (`/rest/v1/`) to prevent free-tier database pausing.
- **Homelab Service Contract**: `homelab.yaml` defines service metadata, empty dependencies/checks, and `homelab-api:/observations` as the observability event sink.
- **Configuration & Secret Key Manifest**: `secrets.yaml` lists homelab configuration keys, including `HOMELAB_JELLYFIN_USERNAME` and redacted secret credentials.
- **Guidelines & Legacy Specs**:
  - `README.md`: Directs users to the consolidated `oneshot` repository and recommends archiving.
  - `HOW.md`: Explains the private key/SOPS workflow using 1Password.
  - `CLAUDE.md`: Documents documentation-first development rules, `AGENTS.md` read-only constraints, and the `oneshot` skills architecture.
  - `SKILLS.md`: A deprecated monolithic skill registry and build algorithm matrix.

## Canonical entry points
- **Keep-Alive Automation**: `.github/workflows/supabase-keepalive.yml` (cron schedule or manual trigger)
- **Encryption Settings**: `.sops.yaml`
- **Homelab Contract**: `homelab.yaml`
- **Documentation & Migration Pointer**: `README.md`, `HOW.md`, and `CLAUDE.md`
<!-- janitor:end:overview -->
