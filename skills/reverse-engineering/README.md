# reverse-engineering — expert RE & binary debugging methodology

A skill that turns your agent into a reverse-engineering specialist: static analysis, dynamic debugging, exploit development, malware analysis, CTF pwn/rev, protocol reversing, memory forensics, hooking — across **Windows PE, Android/APK, iOS, macOS, Linux firmware, .NET/Java managed code**.

## What's inside

- `SKILL.md` — the methodology entry point: binary-format decision tree, universal first steps (file/xxd/strings/checksec), reference routing
- `references/` — 19 deep-dive playbooks:
  - `static-analysis.md`, `dynamic-debugging.md` (GDB+pwndbg/gef, LLDB, strace)
  - `android-re.md`, `ios-re.md`, `windows-re.md`, `macos-kernel-re.md`, `firmware-embedded.md`
  - `frida.md` (hooking, SSL unpinning, Java/Native/ObjC), `ghidra-scripting.md`, `idapython.md`
  - `struct-recovery.md`, `symbol-recovery.md`, `exploit-dev.md`, `malware-analysis.md`, `protocol-re.md`, `managed-code-re.md`, `unicorn-emulation.md`, `anticheat-re.md`
- `tools/` — original MIT-licensed companions:
  - `ida_export_plugin.py` — IDA Pro plugin exporting the IDB to agent-readable plain text
  - `dex_memory_dumper.js` — Frida agent dumping DEX from a running Android process
  - `mcp/` — config snippets for wiring agents to `ida-pro-mcp`, `GhidraMCP`, `r2mcp`

## Install

```bash
cp -r reverse-engineering ~/.agents/skills/        # or ~/.claude/skills/
```

## Usage

Just ask — the skill loads when your request involves decompiling, disassembling, patching, hooking, or debugging binaries:

```
"Reverse engineer this ELF and find what check_license does"
"Analyze this APK for hidden endpoints"
"Dump the DEX from the running app on my device"
"Help me solve this CTF pwn challenge"
```

Best paired with Ghidra / radare2 / IDA / Frida on PATH, but the methodology references stand alone.
