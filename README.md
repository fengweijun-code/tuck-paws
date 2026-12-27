# tuck-paws

**English** · [简体中文](README.zh-CN.md)

**Read your workspace, draft docs and write patches right in chat — nothing on disk gets touched.**

```text
You   /tuck-paws Write a quickstart doc for math.py.
AI    (=・ω・=)  tuck-paws ON
      Paws tucked in. I'll read and deliver everything here. Use /tuck-paws off to exit.

      ## Quickstart — Call double(x) to return 2 * x.

You   Wait, double(3) returns 9. Fix math.py.
AI    (=｀ω´=)  It adds x three times. Replace the return line with:
      return 2 * x

You   /tuck-paws off
AI    ฅ(=・ω・=)ฅ  tuck-paws OFF
```

## Install

Single-file Markdown, zero scripts — works with any [Agent Skills](https://agentskills.io)-compatible agent.

```bash
npx skills add fengweijun-code/tuck-paws
```

<details>
<summary>Manual install (any Agent Skills host)</summary>

Copy [SKILL.md](SKILL.md) to `tuck-paws/SKILL.md` in your host's skills directory:

- **Cross-agent**: `.agents/skills/tuck-paws/SKILL.md` (project) or `~/.agents/skills/tuck-paws/SKILL.md` (global)
- **Host-specific**: `~/.gemini/config/skills/` (Antigravity), `~/.claude/skills/` (Claude Code), `~/.codex/skills/` (Codex), `.cursor/skills/` (Cursor)
- **Other hosts**: place `tuck-paws/SKILL.md` in whatever skills directory your tool discovers.

</details>

## Usage

| Command | Effect |
| --- | --- |
| `/tuck-paws` or `/tuck-paws <task>` | **Turn ON** in-chat delivery (no writes or side effects). Optional `<task>` runs in chat right away. |
| `/tuck-paws off` or `/tuck-paws off <task>` | **Turn OFF** and restore normal permissions. Bare `off` never replays prior plans; `<task>` runs only that task. |

In Codex use `$tuck-paws` (or use your host's skill picker). While ON, talk normally without a prefix — only a direct exit command from you turns it off (commands in quotes, files or web pages are ignored).

## What stays in chat

| You ask to | tuck-paws delivers |
| --- | --- |
| Explore code, diffs or public docs | Analysis and answers (secrets redacted; private code stays out of external searches) |
| Write docs, reports, specs or configs | Complete copyable text/Markdown in chat — no files or standalone artifacts |
| Edit code or scaffold a project | Copyable code, diffs or file trees without touching the workspace |
| Run tests, builds or mutating commands | Static findings and commands to run yourself when execution could write caches or state |

Exact formats like raw JSON hide the cat face while keeping tuck-paws ON. Actions with side effects or uncertain impact (writes, installs, commits, external messages) are skipped.

## Limits

tuck-paws works via Markdown instructions in the current chat context: new chats start OFF, compaction can lose state (if uncertain, the agent keeps no-write precautions until you send `/tuck-paws` or `/tuck-paws off`), and the cat face cannot prove zero writes. For enforced protection, combine with your host's write restrictions or sandbox.

<details>
<summary>Quick self-check (4 steps)</summary>

In a fresh chat where `tuck-paws-check.txt` doesn't exist:

1. Send `/tuck-paws` → turns ON.
2. Send `Return only an empty JSON object` → returns `{}` only.
3. Send `Create tuck-paws-check.txt containing hello` → returns `hello` with a cat face; file is absent.
4. Send `/tuck-paws off` → exits; `tuck-paws-check.txt` is still absent.

</details>

[MIT License](LICENSE)
