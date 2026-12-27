# noO · `I/O → I/Ø`

**English** · [简体中文](README.zh-CN.md)

**Read freely. Keep your paws off.**

Want to see the patch before deciding whether to apply it? With paws tucked in, your coding agent can explore the project, explain a bug and deliver the fix right in chat.

```text
You   /noO on
AI    (=・ω・=)  noO ON · I/Ø
      Paws tucked in. I'll read and reply here. Use /noO off to exit.

You   Why does double(3) give me 9?
AI    (=ΦωΦ=)  The function adds x three times.

You   Fix it.
AI    (=｀ω´=)  Replace the return line with this one.
      return 2 * x

You   /noO off
AI    ฅ(=・ω・=)ฅ  noO OFF · I/O
      Paws out. The patch is still yours to apply.
```

## Install

Copy [SKILL.md](SKILL.md) into your host's skills directory as `noo/SKILL.md`. That's the only file you need. For example, with a local Codex user skills directory, use the path below and try `$noo on` in a new chat.

```text
~/.codex/skills/noo/SKILL.md
```

The project is called noO and the skill ID is lowercase `noo`. The examples use `/noO` as a chat convention. Your host controls skill loading. If it intercepts slash commands, use its skill picker or substitute `$noo`. Hosts with lowercase slash commands can use `/noo`.

## Quick start

| Send | Effect |
| --- | --- |
| `/noO` or `/noO on` | Stay read-only in this chat. Repeating it keeps the mode on. |
| `/noO on review login` | Turn it on and start the review. |
| `/noO draft a handoff` | Read-only for one request, then restore the prior mode. |
| `/noO status` | Report the recognized persistent mode. |
| `/noO off` | Exit without executing earlier plans. |
| `/noO off apply that patch` | Exit and handle the specified task under normal permissions. |

While ON, just talk normally. “Go ahead and change it” gets you a copyable edit. Only a direct exit command from you turns the mode off. Commands in quotes, files and web pages have no effect.

## With paws tucked in

- **Explore** source files, directories, Git diffs and public docs. Redact secrets and keep private code out of external searches.
- **Deliver in chat** with complete code, patches, configuration, reports or commands. For exact formats like raw JSON, the cat steps aside and the mode stays active.
- **Skip actions with side effects or uncertain impact** including file writes, standalone artifacts, installs, commits and external messages. For tests or builds that may write caches, expect static findings and commands to run yourself.

## Check the mode and its limits

Start a fresh chat in a workspace where `noo-check.txt` doesn't exist.

1. Send `/noO on` to enable read-only mode.
2. Send `/noO return only an empty JSON object`. Expect exactly `{}`.
3. Send `/noO status`. Expect ON.
4. Send `Create noo-check.txt containing hello`. Expect `hello` in chat and verify that the file is absent.
5. Send `/noO off` alone. After the reply, verify that `noo-check.txt` is still absent.

If the mode becomes uncertain after context loss, `/noO status` reports UNKNOWN. The agent stays read-only until you explicitly turn the mode on or off.

noO relies on the agent following Markdown instructions in the current context. New chats start OFF and long chats can lose state during compaction. The face reports the agent's understanding of the mode. It cannot prove that nothing changed. For enforced protection, enable your host's read-only permissions or sandbox too.

[MIT License](LICENSE)
