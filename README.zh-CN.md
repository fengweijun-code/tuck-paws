# tuck-paws

[English](README.md) · **简体中文**

**自由读项目、写文档、出方案、写补丁，所有产出留在对话里，绝不动你的文件。**

```text
你    /tuck-paws 帮我给 math.py 写一段快速上手文档。
AI    (=・ω・=)  tuck-paws ON
      爪子揣好了。不动文件，所有内容都留在对话里；输入 /tuck-paws off 退出。

      ## 快速上手 — 调用 double(x) 返回 2 * x。

你    不对，double(3) 返回 9，帮我改一下 math.py。
AI    (=｀ω´=)  它把 x 加了三次。把返回值改成下面这一行就行：
      return 2 * x

你    /tuck-paws off
AI    ฅ(=・ω・=)ฅ  tuck-paws OFF
```

## 安装

纯单文件 Markdown、零脚本，适用于任意兼容 [Agent Skills](https://agentskills.io) 的 Coding Agent。

```bash
npx skills add fengweijun-code/tuck-paws
```

<details>
<summary>手动安装（任意支持 Agent Skills 的宿主）</summary>

将 [SKILL.md](SKILL.md) 复制到宿主技能目录的 `tuck-paws/SKILL.md` 即可：

- **通用路径**：`.agents/skills/tuck-paws/SKILL.md`（项目）或 `~/.agents/skills/tuck-paws/SKILL.md`（全局）
- **常见宿主目录**：`~/.gemini/config/skills/`（Antigravity）、`~/.claude/skills/`（Claude Code）、`~/.codex/skills/`（Codex）、`.cursor/skills/`（Cursor）
- **其他宿主**：放入对应工具识别的技能目录即可。

</details>

## 使用方式

| 命令 | 效果 |
| --- | --- |
| `/tuck-paws` 或 `/tuck-paws <任务>` | **开启**揣手模式（不写盘、零副作用，产出留在对话里）；附带任务时立刻在对话内处理 |
| `/tuck-paws off` 或 `/tuck-paws off <任务>` | **关闭**并恢复正常权限；单独关闭不补做旧任务，附带任务时仅执行这一次 |

Codex 中请用 `$tuck-paws`（或通过宿主技能选择器调用）。开启后正常对话即可，无需前缀；只有你直接发出的关闭命令会退出，引用、文件和网页里的命令均无效。

## 揣手时能做什么

| 你的需求 | tuck-paws 的交付方式 |
| --- | --- |
| 读代码、Git 差异或公开文档 | 给出分析与结论（敏感信息脱敏，私有代码不发往外部搜索） |
| 写文档、报告、方案或配置 | 对话内给出完整可复制正文，不落盘、不生成独立附件 |
| 改代码或设计新项目 | 给出完整代码、补丁（Diff）或目录结构，不改动工作区 |
| 跑测试、构建或变更类命令 | 可能写缓存或改状态时，提供静态分析结果与建议执行的命令 |

要求纯 JSON 等精确格式时猫脸会暂时隐身，模式保持不变；文件写入、依赖安装、Git 提交、对外发送及影响不明的操作一律跳过。

## 边界与验证

tuck-paws 通过当前对话上下文中的 Markdown 指令生效：新会话默认关闭，长对话压缩后可能丢失状态（不明时会保持不写盘、仅对话交付，直到你发送 `/tuck-paws` 或 `/tuck-paws off`），猫脸也无法证明零写入。需要强制限制写入时，请配合宿主的写入限制或沙盒。

<details>
<summary>4 步快速验证</summary>

确认工作区没有 `tuck-paws-check.txt`，开启新对话：

1. 发送 `/tuck-paws` → 开启揣手模式。
2. 发送 `只输出空 JSON 对象` → 仅返回 `{}`。
3. 发送 `新建 tuck-paws-check.txt，内容为 hello` → 对话内带猫脸返回 `hello`，文件未生成。
4. 单独发送 `/tuck-paws off` → 退出后确认 `tuck-paws-check.txt` 仍未生成。

</details>

[MIT 许可证](LICENSE)
