# Hermes local-external staging deployment

This deployment is intentionally isolated from the production Hermes profile and MemoryOS.

## Pinned source

- Upstream release: `v0.8.3`
- Upstream commit: `e1014cc790da502effacdb4bc914f8eea670606e`
- Local image: `hindsight:nik-v0.8.3-hle2`, deployed by immutable image ID
- Fork branch: `hermes-local-external`

## Runtime contract

- API: `http://10.0.0.203:18888` on the trusted LAN only; container port `8888`
- WebUI: `http://10.0.0.203:19999` on the trusted LAN only; container port `9999`
- Network: external Docker bridge `hindsight-staging-net`
- Data: `/mnt/applications/appdata/hindsight-staging/data` mounted at `/home/hindsight/.pg0`
- Secrets: `/mnt/applications/appdata/hindsight-staging/secrets/hindsight.env`, root-only mode `0600`
- Limits: 4 CPUs, 8 GiB memory, 1024 PIDs
- Hardening: all Linux capabilities dropped and `no-new-privileges` enabled
- Logs: local JSON logs, 10 MiB per file, three files retained
- Autostart: disabled while this remains an isolated evaluation deployment

The real environment file is created on Tower by copying the existing approved OpenRouter credential internally. Its value must never be printed, copied into Git, or placed in reports.

The Unraid template consumes that root-only file through `--env-file` and binds
both ports explicitly to `10.0.0.203`; it does not store the key or publish the
ports on every host interface.

The Python runtime is installed from `requirements-standalone.lock`, exported
from the upstream v0.8.3 workspace lock with hashes. Regenerate it only as an
intentional dependency update and re-run the dependency audit before building.

The staging model is `qwen/qwen3.5-9b` through the native Hindsight `openrouter`
provider, with reasoning disabled so Hindsight's short startup probe and
structured memory calls return content within their token budgets. Local
embedding and reranking models avoid sending memory text to additional
embedding or reranking services. OpenTelemetry export is disabled.

## Startup and health

Create `hindsight-staging-net`, prepare the appdata directories, build the pinned image from this commit, then start with the supplied Compose contract or equivalent `docker create` arguments. Readiness is `GET /health` on the API port. Hermes staging must not start until this check passes.

Do not attach production Hermes or disable MemoryOS. The isolated Hermes profile uses the private LAN API address because the production gateway runs in a separate VM, not on the Docker bridge.
