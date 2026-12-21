# agent-skills-pack

> A pack of battle-tested skills for AI agents — drop-in `SKILL.md` modules that make Claude Code, OpenCode and any skill-aware agent noticeably better at real tasks.

🛒 **Full 44-prompt pack → [Payhip (USDT)](<PAYHIP_URL>) · [Gumroad](https://bycjl.gumroad.com/l/bkixgt)** ｜ 🎁 [Free sample: 3 prompts](samples/free-3-prompts.md)

Each skill is self-contained: a `SKILL.md` instruction file the agent loads on demand, plus optional `scripts/` and `references/`. No runtime, no dependencies beyond Python 3 for the two CLI helpers. MIT licensed.

## Why a skill pack?

Agents are only as good as the instructions they load. These skills were curated from a working library of 20+ skills and stress-tested in daily use — writing, regex, and MCP server development included. Install a few and the difference is immediate.

## Included skills

### ai-deodorizer — remove AI writing patterns

Detects 25 signs of AI-generated writing ("delve", "moreover", em-dash spam, hedge stacks, formulaic structure) and rewrites text to sound human, using a two-round strategy: de-pattern first, then inject voice.

```
Use it:   "Humanize this draft" / "Remove signs of AI writing"
CLI:      python3 scripts/humanize.py draft.md
```

- `SKILL.md` — the detector checklist + rewriting protocol
- `scripts/METHODOLOGY.md` — how the 25 patterns were derived

*Originally published by [@xx235300](https://github.com/xx235300/ai-deodorizer) on ClawHub (MIT).*

### regex-toolkit — regex from the command line

Test, match, extract, replace, explain, and validate regular expressions without leaving the terminal. Ships 25+ named patterns (email, URL, IPv4, phone, date, UUID…) usable by name. Zero external dependencies.

```
python3 scripts/regex_toolkit.py test '\d+' --text 'abc 123 def'
python3 scripts/regex_toolkit.py findall email --text 'ping hello@example.com'
python3 scripts/regex_toolkit.py explain '(?P<year>\d{4})-(\d{2})-(\d{2})'
```

*Originally published by [@johnnywang2001](https://github.com/johnnywang2001) on ClawHub.*

### mcp-best-practices — build production MCP servers

A decision reference (not a tutorial) for building Model Context Protocol servers with the TypeScript SDK: transport selection, tool/schema design, error handling, security & OAuth, performance, known SDK bugs, and the v2 migration path. Includes 7 deep-dive references and a version-gated quick-reference table.

```
Use it:  "Review my MCP server" / "Help me pick a transport"
Refs:    references/transport-patterns.md, security-auth.md, v2-migration.md, ...
```

*Originally published by [@tenequm](https://github.com/tenequm) on ClawHub; upstream SDK docs Apache-2.0.*

### universal-video-director — turn any idea into a produced video

An end-to-end production pipeline for short videos, AI dramas, and comic-motion: source analysis → story → asset lock → staging → storyboard → video prompts → production → edit/compose → review, with **one JSON-schema-validated artifact per stage** so the validator pinpoints exactly which stage went wrong. Ships 11 stage schemas, a full example project, and a standard-library-only validator.

```
Use it:  "Make a 60s promo from this idea" / "Diagnose why my storyboard has continuity errors"
Check:   python3 scripts/uvd_validate.py <project_dir>
```

- `SKILL.md` — orchestrator flow; `references/stages/` — per-stage methods
- `assets/schemas/` — JSON schemas; `assets/examples/demo/` — a complete sample project

*By [linkxzhou](https://github.com/linkxzhou/universal-video-director) (MIT). Thanks to the upstream repo — this pack mirrors it for convenience.*

### reverse-engineering — RE & binary debugging methodology

Expert-level reverse engineering across Windows PE, Android/APK, iOS, macOS kernel, firmware, and .NET/Java managed code: static analysis, dynamic debugging (GDB/pwndbg, LLDB), Frida hooking, Ghidra/IDA scripting, struct & symbol recovery, exploit dev, malware analysis, CTF pwn/rev. Includes 19 reference playbooks plus original tools (IDA export plugin, DEX memory dumper, MCP wiring snippets).

```
Use it:  "Reverse engineer this ELF" / "Analyze this APK" / "Help with this pwn challenge"
Refs:    references/static-analysis.md, frida.md, android-re.md, ...
Tools:   tools/ida_export_plugin.py, tools/dex_memory_dumper.js
```

### doc-search — search your local docs like a pro

BM25 inverted index + query expansion + grep over any local document library (Obsidian vault, wiki, notes). Zero external dependencies; incremental indexing; bilingual (EN/CN) query expansion built in.

```
python3 scripts/build_index.py ~/obsidian          # index once (incremental after)
python3 scripts/search.py "your query" --docs-dir ~/obsidian --topk 5
```

*Originally published on ClawHub.*

## Installation

Copy any skill folder into your agent's skills directory:

```bash
# Claude Code / OpenCode / Claw-style agents
cp -r skills/regex-toolkit ~/.agents/skills/        # or ~/.claude/skills/
```

Then just ask your agent to use it — skills auto-load via their trigger descriptions. The Python scripts run standalone with Python 3.9+.

## Roadmap

More skills in this pack's pipeline:

- **tag-memory** — tagged long-term memory system (BM25, human review)
- **multi-skill-eval** — rubric-based evaluation for agent skills (25-criterion scoring)

## The 5-repo matrix

This pack is the first repo of a planned matrix of focused repositories:

| Repo | Scope | Status |
|---|---|---|
| **agent-skills-pack** (this repo) | General-purpose agent skills: writing, regex, MCP, docs, RE, video | ✅ Live |
| **agent-video-studio** | Video & AI-drama production toolkit centered on universal-video-director | 🔜 Planned |
| **reverse-engineering-kit** | Full RE workspace: methodology + tools + example binaries | 🔜 Planned |
| **claude-skills-cn** | Chinese-market skill collection (creator-economy skills for 闲鱼/抖音/小红书) | 🔜 Planned |
| **prompt-craft-lab** | Prompt engineering patterns & evaluation harness | 🔜 Planned |

All repos cross-link and share the same MIT license and support footer.

## Attribution & license

Skills in this pack originate from ClawHub and keep their authors' credit above; the pack itself is **MIT** (see [LICENSE](LICENSE)). `mcp-best-practices` additionally carries the upstream Apache-2.0 text as `skills/mcp-best-practices/LICENSE.txt`.

## Support this pack

- 🛒 Digital product bundles: [Gumroad — &lt;TBD&gt;](https://example.gumroad.com/l/agent-skills-pack)
- 💌 Newsletter (new skills + changelogs): [Subscribe — &lt;TBD&gt;](https://buttondown.email/tbd)
- ☕ Sponsor: [GitHub Sponsors](https://github.com/sponsors/usdt-agent) · [Ko-fi (crypto OK)](https://ko-fi.com/tbd)

## More from this author

- 🛒 [44-prompt agent pack — Gumroad](https://bycjl.gumroad.com/l/bkixgt) · [Payhip (pay with USDT)](<PAYHIP_URL>) — the companion product: 44 battle-tested prompts for daily agent work.
- 💌 [Newsletter — <TBD>](https://buttondown.email/tbd) — new skills, prompt drops, and changelogs.
- 🧰 [More open-source skills → <TBD>](https://github.com/osak111) — watch the org/repo for the next batch (video pipeline, reverse engineering).
