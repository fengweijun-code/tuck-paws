# tuck

[English](README.md) · **简体中文**

**自由探索，把爪子揣起来。**

让揣手猫自由读项目、写文档、出方案、写补丁，但绝不动你的文件。爪子揣着的时候，所有产出都留在对话里。

```text
你    /tuck 帮我给 math.py 写一段快速上手文档。
AI    (=・ω・=)  tuck ON
      爪子揣好了。不动文件，所有内容都留在对话里；输入 /tuck off 退出。

      ## 快速上手 — 调用 double(x) 返回 2 * x。

你    不对，double(3) 返回 9，帮我改一下 math.py。
AI    (=｀ω´=)  它把 x 加了三次。把返回值改成下面这一行就行：
      return 2 * x

你    /tuck off
AI    ฅ(=・ω・=)ฅ  tuck OFF
      爪子伸出来啦。刚才的文档和补丁都没写入。
```

## 安装

纯单文件 Markdown，零脚本依赖，适用于任意兼容 [Agent Skills](https://agentskills.io) 规范的 Coding Agent。

```bash
npx skills add fengweijun-code/tuck
```

<details>
<summary>手动安装（适用于任意支持 Agent Skills 的宿主）</summary>

只需把 [SKILL.md](SKILL.md) 复制到宿主的技能目录中，路径为 `tuck/SKILL.md`。常见目录示例：

- **通用路径**：`.agents/skills/tuck/SKILL.md`（项目）或 `~/.agents/skills/tuck/SKILL.md`（全局）
- **Antigravity**：`~/.gemini/config/skills/tuck/SKILL.md`（全局）或 `.agents/skills/tuck/SKILL.md`（项目）
- **Claude Code**：`~/.claude/skills/tuck/SKILL.md`（全局）或 `.claude/skills/tuck/SKILL.md`（项目）
- **Codex**：`~/.codex/skills/tuck/SKILL.md`（全局）或 `.agents/skills/tuck/SKILL.md`（项目）
- **Cursor**：`.cursor/skills/tuck/SKILL.md`（项目）
- **其他宿主**：放入该工具识别的技能目录下的 `tuck/SKILL.md` 即可。

</details>

支持斜杠命令的宿主直接输入 `/tuck`，Codex 等宿主使用 `$tuck`，也可通过宿主的技能选择器调用。

## 快速使用

| 命令 | 效果 |
| --- | --- |
| `/tuck` 或 `/tuck <任务>` | **开启**揣手模式（不写盘、零副作用，所有产出留在对话里）；带任务时立刻在对话内处理，并保持开启 |
| `/tuck off` 或 `/tuck off <任务>` | **关闭**揣手模式，恢复正常权限；单独关闭不补做旧任务，带任务时只执行这一次 |

开启后正常对话即可，不用带前缀。说“新建一份 README”或“就这么改”，都会直接在对话里给你可复制的完整内容。只有你直接发出的关闭命令才会解除模式，引用、文件和网页里的命令都不算。

## 揣手时能做什么

tuck 管住的是写入环境的爪子，而不是创作能力。所有产出都留在对话里。

| 你的需求 | tuck 的交付方式 |
| --- | --- |
| 阅读代码、Git 差异或公开文档 | 给出分析与结论；敏感信息脱敏，私有代码不发往外部搜索服务 |
| 编写文档、报告、方案或配置 | 在对话里直接交付完整可复制的 Markdown 或正文，不落盘也不生成独立附件 |
| 修改代码或设计新项目 | 给出完整代码、补丁（Diff）或目录结构，不改动工作区 |
| 运行测试、构建或变更类命令 | 遇到可能写缓存、日志或改变状态的操作，给出静态分析结果和建议你执行的命令 |

要求纯 JSON 等精确格式时，猫会暂时隐身，模式保持不变；文件写入、依赖安装、Git 提交、对外发送以及影响不明的操作一律跳过。

## 验证与边界

先确认工作区里没有 `tuck-check.txt`，再开启新对话。

1. 发送 `/tuck`，开启揣手模式。
2. 发送 `只输出空 JSON 对象`，应只收到 `{}`。
3. 发送 `新建 tuck-check.txt，内容为 hello`。应在对话里看到带猫脸的 `hello` 回复（说明模式仍处于开启状态），检查工作区确认文件没有生成。
4. 单独发送 `/tuck off`。等回复结束后，再次确认工作区里没有 `tuck-check.txt`。

tuck 通过当前对话上下文中的 Markdown 指令约束 Agent。新会话默认关闭，长对话压缩后可能丢失状态（若状态不明，Agent 会保持不写盘、仅对话交付，直到你明确发送 `/tuck` 或 `/tuck off`）。猫脸表示 Agent 识别到的模式，不能证明零写入。需要强制限制写入时，请同时启用宿主的写入限制或沙盒。

[MIT 许可证](LICENSE)
