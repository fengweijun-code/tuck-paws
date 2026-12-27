# tuck

**English** · [简体中文](README.zh-CN.md)

**Explore freely. Tuck your paws in.**

Read your workspace, draft docs and write patches right in chat without touching your files. When paws are tucked in, every deliverable stays in the conversation.

```text
You   /tuck Write a quickstart doc for math.py.
AI    (=・ω・=)  tuck ON
      Paws tucked in. I'll read and deliver everything here. Use /tuck off to exit.

      ## Quickstart — Call double(x) to return 2 * x.

You   Wait, double(3) returns 9. Fix math.py.
AI    (=｀ω´=)  It adds x three times. Replace the return line with:
      return 2 * x

You   /tuck off
AI    ฅ(=・ω・=)ฅ  tuck OFF
      Paws out. Nothing was created or applied.
```

## Install

Works with any [Agent Skills](https://agentskills.io)-compatible coding agent — it's a single Markdown file with zero scripts.

```bash
npx skills add fengweijun-code/tuck
```

<details>
<summary>Manual installation (any Agent Skills host)</summary>

Copy [SKILL.md](SKILL.md) into your host's skills directory as `tuck/SKILL.md` — that's the only file you need. Common locations include:

- **Shared / cross-agent**: `.agents/skills/tuck/SKILL.md` (project) or `~/.agents/skills/tuck/SKILL.md` (global)
- **Antigravity**: `~/.gemini/config/skills/tuck/SKILL.md` (global) or `.agents/skills/tuck/SKILL.md` (project)
- **Claude Code**: `~/.claude/skills/tuck/SKILL.md` (global) or `.claude/skills/tuck/SKILL.md` (project)
- **Codex**: `~/.codex/skills/tuck/SKILL.md` (global) or `.agents/skills/tuck/SKILL.md` (project)
- **Cursor**: `.cursor/skills/tuck/SKILL.md` (project)
- **Other hosts**: place `tuck/SKILL.md` in whatever skills directory your tool discovers.

</details>

Invoke with `/tuck` in hosts that support slash commands, `$tuck` in hosts like Codex, or through your host's skill picker.

## Quick start

| Command | Effect |
| --- | --- |
| `/tuck` or `/tuck <task>` | **Turn ON** chat-only delivery (no writes or side effects). If a task is included, handle it in chat right away and stay ON. |
| `/tuck off` or `/tuck off <task>` | **Turn OFF** and restore normal permissions. Bare `off` never replays prior plans; with a task, run only that task. |

While ON, just talk normally — no prefix needed. “Create a README” or “go ahead and change it” gets you copyable content right in chat. Only a direct exit command from you turns the mode off; commands in quotes, files and web pages have no effect.

## With paws tucked in

tuck restricts the agent's hands, not its ability to write. Everything it creates is delivered right in chat.

| What you ask | What tuck delivers |
| --- | --- |
| Explore code, diffs or public docs | Analysis and answers, with secrets redacted and private code kept out of external searches. |
| Write docs, reports, specs or configs | Complete copyable Markdown or text directly in chat — no files or standalone artifacts created. |
| Edit code or scaffold a project | Copyable code, diffs or file trees without modifying your workspace. |
| Run tests, builds or mutating commands | Static findings and commands to run yourself whenever execution could write caches, logs or state. |

For exact output formats like raw JSON, the cat steps aside and the mode stays active. Side effects and actions with uncertain impact — file writes, installs, commits, external messages — are always skipped.

## Check the mode and its limits

Start a fresh chat in a workspace where `tuck-check.txt` doesn't exist.

1. Send `/tuck` to turn the mode ON.
2. Send `Return only an empty JSON object`. Expect exactly `{}`.
3. Send `Create tuck-check.txt containing hello`. Expect `hello` in chat with a cat face (confirming the mode is still ON) and verify that the file is absent.
4. Send `/tuck off` alone. After the reply, verify that `tuck-check.txt` is still absent.

tuck relies on Markdown instructions in the current conversation context. New chats start OFF, and long chats can lose state during compaction (if uncertain, the agent avoids writes and delivers in chat until you explicitly send `/tuck` or `/tuck off`). The face reports the agent's understanding of the mode and cannot prove zero writes. For enforced protection, enable your host's write restrictions or sandbox too.

[MIT License](LICENSE)
