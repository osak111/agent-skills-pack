# doc-search — local document search for agents

Search any local document library (Obsidian vault, wiki, notes, README archives…) with a **BM25 inverted index + query expansion + grep** pipeline. Zero external dependencies — pure Python 3.

## What it does

1. **Builds an index** over your docs directory (incremental, cached in `.cache/index.json`)
2. **Expands the query** with synonyms and EN/CN variants (done by the agent)
3. **BM25 ranking** returns the top-K candidate files
4. **Greps** inside the winners for exact line-level locations

## Install

```bash
cp -r doc-search ~/.agents/skills/        # or ~/.claude/skills/
```

## Usage

```bash
# One-time index build (re-run incrementally anytime)
python3 scripts/build_index.py ~/obsidian

# Search
python3 scripts/search.py "your query" --docs-dir ~/obsidian --topk 5
```

Output is a JSON array `[{path, rel, score, title, summary}, …]` the agent turns into file + line citations.

| Flag | Default | Meaning |
|---|---|---|
| `--topk` | `5` | Number of results |
| `--ext` | `md,txt,rst,org` | Extensions to index |
| `--index` | `<docs_dir>/.doc-search/index.json` | Custom index path |

Works great with bilingual vaults — query expansion covers Chinese/English variants automatically.

*Originally published on ClawHub (doc-search).*
