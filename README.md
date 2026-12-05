# cited-hosted

The web front end for [cited](https://github.com/OrenSegal/cited): a free link check and a paid certificate page. **It is not deployed.** It has no public URL.

This repository was split from OrenSegal/cited on 2026-12-05 with its git history (`git filter-branch` of `hosted/`, `api/index.py`, `vercel.json` and the hosted tests). A cited plugin install does not copy this app.

```mermaid
flowchart LR
  V["Vercel: api/index.py"] --> W["hosted/webapp.py"]
  W --> E["cited/ submodule: skills/cited/scripts (cited's engine)"]
  W --> S["hosted/storage.py: local files or Supabase"]
  T["tests/test_hosted.py, tests/test_recheck.py"] --> W
```

## Dependency on cited

The app imports cited's engine (`extract`, `verify_claims`, `certificate`, `safe_fetch`). The engine comes from the git submodule `cited/`, pinned to one commit of OrenSegal/cited. cited is not a pip package, so the submodule is the pin.

To move the pin:

```sh
git -C cited fetch origin
git -C cited checkout <commit or tag>
git add cited
git commit -m "Pin cited at <commit or tag>"
```

## Run it

Requires Python 3.10 or later. The app uses only the standard library.

```sh
git clone --recurse-submodules https://github.com/OrenSegal/cited-hosted.git
cd cited-hosted
CITED_ACCESS_CODES=try-me python3 hosted/webapp.py
```

Open http://127.0.0.1:8000. [hosted/README.md](hosted/README.md) gives the environment variables.

## Test it

```sh
git submodule update --init
python -m pip install -r requirements-dev.txt
python -m ruff check .
python -m pytest tests -v
```

CI (`.github/workflows/ci.yml`) runs the same three commands.

## Deploy it

Follow [hosted/DEPLOY-RUNBOOK.md](hosted/DEPLOY-RUNBOOK.md). The Vercel project imports this repository, with the repository root as the root directory.
