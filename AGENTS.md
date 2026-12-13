# Agent notes — Personal Groktor

Rust CLI that turns personal wearable/health exports into a local brief. Insights are for **self-reflection only — not medical advice**. Do not invent product features beyond the repo roadmap.

## Everyday commands

| Command | Purpose |
|---------|---------|
| `ingest <path>` | Load `.csv` or `.json` into SQLite |
| `analyze [--from DATE] [--to DATE]` | Rule engine; store findings |
| `brief [--day DATE] [--week] [--llm] [--llm-backend grok\|local] [--out PATH]` | Day/week wellbeing brief |
| `digest …` | Alias of `brief` |
| `export [--inbox DIR]` | Rollback-mode snapshot as `DIR/data.db`. Default inbox `/var/lib/warehouse-inbox/health` (`GROKTOR_EXPORT_INBOX`). Live DB stays WAL. |

Global `--db PATH` or `GROKTOR_DB` overrides the default database (`~/.local/share/personal_groktor/data.db` on Linux).

Typical loop: `ingest` → `analyze` (optional; `brief` re-runs rules) → `brief`.

`export` writes one rollback-mode `data.db` for the warehouse loader. The default inbox is `/var/lib/warehouse-inbox/health` (`3750` `sam:warehouse`, parent `/var/lib/warehouse-inbox` is `0750` `root:warehouse`). Override it with `--inbox` or `GROKTOR_EXPORT_INBOX`. There is no network listener. Run it as sam. The snapshot is built with `VACUUM INTO` in a private `0700` directory, where `integrity_check` and the rollback journal check run before publish. The inbox is opened once and every later inbox step uses that directory fd: `openat` of `.data.db.<random>.tmp` (`O_EXCL`, mode 0640), `renameat` over `data.db`, then `fsync` of the directory fd. The temp file is published only when its group matches the inbox directory's group, so mode `0640` is not left on the process's primary group. The published file is not reopened by name. Header bytes 18 and 19 of the snapshot are 1. Symlinks are refused. A busy live writer cannot make the export run past 60 seconds. The next export removes only this user's stale `groktor-export-<uuid>` directories and `.data.db.<uuid>.tmp` files older than 120 seconds, and it does not follow symlinks. A failure before `renameat` removes the temp file, leaves the previous `data.db`, and exits non-zero. After `renameat`, the snapshot is published; a later sidecar or directory-fsync problem is logged and does not undo the replace. A missing `--db`, a 0-byte file, a non-SQLite file, or a SQLite file without the groktor tables is an error. Export opens that path read-only and does not create, migrate, or change its journal mode. The live database stays `journal_mode=WAL`.

## LLM

`brief --llm` / `digest --llm` is the on-switch. `--llm-backend` defaults to `grok`.

### Grok (default)

| Variable | Meaning |
|----------|---------|
| `XAI_API_KEY` | Required |
| `XAI_BASE_URL` | Default `https://api.x.ai/v1` |
| `XAI_MODEL` | Default `grok-3` |

### Local OpenAI-compatible (Spark vLLM, Ollama, …)

No phone-home default. Base URL and model are required.

| Variable | Meaning |
|----------|---------|
| `GROKTOR_LLM_BASE` or `LLM_API_BASE` | Required, e.g. `http://127.0.0.1:8000/v1` |
| `GROKTOR_LLM_MODEL` or `LLM_MODEL` | Required served model id |
| `GROKTOR_LLM_API_KEY` or `LLM_API_KEY` | Optional; if unset the bearer token is `local` |

Example against a Spark box running vLLM:

```bash
export GROKTOR_LLM_BASE=http://127.0.0.1:8000/v1
export GROKTOR_LLM_MODEL=your-served-model
cargo run -- brief --llm --llm-backend local
```

Groktor POSTs `{base}/chat/completions`. `digest.llm_backend` is stored as `"grok"` or `"local"`.

## Guardrails

- Do not diagnose, prescribe, or present output as clinical advice.
- Keep analysis local; only `--llm` sends a prompt to the selected backend.
- Prefer unit tests with no network for backend selection and missing config.
