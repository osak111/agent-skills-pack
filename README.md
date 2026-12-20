# agent-skills-pack

> A pack of battle-tested skills for AI agents — drop-in `SKILL.md` modules that make Claude Code, OpenCode and any skill-aware agent noticeably better at real tasks.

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

## Installation

Copy any skill folder into your agent's skills directory:

```bash
# Claude Code / OpenCode / Claw-style agents
cp -r skills/regex-toolkit ~/.agents/skills/        # or ~/.claude/skills/
```

Then just ask your agent to use it — skills auto-load via their trigger descriptions. The Python scripts run standalone with Python 3.9+.

## Roadmap

Skills under evaluation for the next batch:

- **universal-video-director** — end-to-end AI short-drama / video production pipeline (one artifact + JSON schema per stage, with a validator that pinpoints which stage went wrong). Attribution cleanup pending: upstream homepage points to a third-party repo.
- **reverse-engineering** — expert RE & binary-debugging methodology (static/dynamic analysis, Frida, Ghidra, platform-specific references). Pending English reference review.

## Attribution & license

Skills in this pack originate from ClawHub and keep their authors' credit above; the pack itself is **MIT** (see [LICENSE](LICENSE)). `mcp-best-practices` additionally carries the upstream Apache-2.0 text as `skills/mcp-best-practices/LICENSE.txt`.

## Support this pack

- 🛒 Digital product bundles: [Gumroad — &lt;TBD&gt;](https://example.gumroad.com/l/agent-skills-pack)
- 💌 Newsletter (new skills + changelogs): [Subscribe — &lt;TBD&gt;](https://buttondown.email/tbd)
- ☕ Sponsor: [GitHub Sponsors](https://github.com/sponsors/usdt-agent) · [Ko-fi (crypto OK)](https://ko-fi.com/tbd)
