## Stack
OpenSearch (version undetected), Docker, shell/YAML configuration. No application language runtime detected beyond container tooling.

## Constraints
Never modify:
- `docker-compose.lock` or any lock files if present
- Any file containing credentials, secrets, or API keys
- Generated OpenSearch index mappings marked as auto-generated
- Migration or snapshot files for index state
- `Dockerfile` base image digests (pin changes require explicit instruction)

## Conventions
- Configuration is container-driven; changes belong in Docker or OpenSearch config files
- Index templates and settings live in dedicated config files — do not inline into Dockerfiles
- Test by validating JSON/YAML syntax before committing; no broken configs
- One concern per file: index templates, cluster settings, and pipeline configs are separate files

## Dependency manifests
- `Dockerfile` — base image and installed package versions
- `docker-compose.yml` — service versions and environment pinning
- Any `requirements.txt` or equivalent if a helper script is present (verify at runtime)

## Agent rules
- `opensearch_index_config_tuning`: edit only index template and settings files; do not touch Dockerfile
- `cve_scan`: read-only analysis; flag findings, do not auto-patch without instruction
- `security`: never remove auth/TLS config; flag but do not auto-resolve credential exposure
- `dependency_freshness`: update versions in `Dockerfile` and `docker-compose.yml` only; run lint after
- `infra_remediation`: act only when explicitly triggered by `h2_infra_health` output
- All agents: validate JSON and YAML are well-formed before finalising any change
