# OpenBench has moved to CaseLaw Guard

This repository is archived and read-only. OpenBench's Australian citation-index
functionality now lives in [CaseLaw Guard](https://github.com/l0cka/caselaw-guard).

Do not install the `openbench` package from PyPI. That name belongs to an
unrelated LLM-evaluation project.

## Migrate

Install the consolidated package:

```bash
python3 -m pip install "caselaw-guard==0.2.0"
```

Download the [versioned Australian index](https://github.com/l0cka/caselaw-guard/releases/tag/australian-index-2026-08-01),
then verify a document offline:

```bash
caselaw-guard verify draft.md \
  --no-courtlistener \
  --au-index /path/to/australian-index-2026-08-01.json
```

Run the replacement API:

```bash
CASELAW_GUARD_AU_INDEX=/path/to/australian-index-2026-08-01.json \
  uvicorn caselaw_guard.api:app --host 0.0.0.0 --port 8000
```

CaseLaw Guard 0.2.0 reads existing OpenBench indexes. To write a copy in the
new canonical format without changing the original file:

```bash
caselaw-guard au-index migrate legacy-index.json --output canonical-index.json
```

See the [CaseLaw Guard documentation](https://github.com/l0cka/caselaw-guard#readme)
and [0.2.0 release notes](https://github.com/l0cka/caselaw-guard/releases/tag/v0.2.0)
for the consolidated CLI, REST API and MCP server.

## Historical record

OpenBench's source, `v0.1.0` tag, licences and Git history remain available for
provenance. The code is Apache-2.0. The fixture and released index data are
CC-BY-4.0; see [`LICENSE-DATA`](LICENSE-DATA) and [`DATA_SOURCES.md`](DATA_SOURCES.md).
