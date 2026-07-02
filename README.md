# Vibe Coding PRD Writer

`vibe-coding-prd` 是一个面向 Claude Code、Codex 等编码 Agent 的 PRD 转写 skill。它可以把原始需求、飞书/ Lark 文档链接、已有 PRD、竞品分析、产品分析或零散想法，整理成一份更适合编码 Agent 直接实现的精简 Markdown PRD。

它的重点不是写商业叙事，而是提取开发真正需要的信息：用户、场景、痛点、产品形态、功能范围、优先级、技术栈建议、界面结构、详细交互、AI Agent 工作流、数据/权限和可测试的验收标准。

## 这个 Skill 是干嘛的？

这个 skill 用来解决一个常见问题：很多 PRD 或需求材料对人类沟通有用，但对编码 Agent 来说太散、太长、太偏业务背景，导致实现时容易跑偏。

`vibe-coding-prd` 会把这些材料转成“编码 Agent 友好”的 PRD：

- 去掉不影响实现的市场背景、口号和重复说明。
- 保留实现需要的范围、页面、流程、数据、规则、异常和验收标准。
- 对模糊需求先追问，不直接猜。
- 对功能做 MVP/优先级拆分。
- 对 AI 产品补充 Agent 工作流、提示词结构和 Tool 体系。
- 最终输出一份完整 Markdown PRD，可直接交给 Claude Code、Codex 或其他开发 Agent。

## 适用范围

适合使用：

- 你有一份原始 PRD，想转成适合 vibe coding 的实现 PRD。
- 你有飞书/ Lark 文档链接，希望提取其中的产品需求。
- 你有竞品分析或产品分析，希望整理成可开发的功能方案。
- 你只有一个模糊想法，需要先被追问再形成 PRD。
- 你要做 AI Agent、自动化工作流、内部工具、Web 应用、后台系统、插件或脚本。
- 你希望把需求交给 Claude Code / Codex / Cursor Agent 等工具开发。

不适合使用：

- 只想写市场宣传文案、融资 BP 或品牌故事。
- 已经有非常明确的工程 issue，只需要改几行代码。
- 不希望经过需求确认，只想让 Agent 自由发挥。
- 需要完整高保真 UI 设计稿，而不是编码前 PRD。

## 使用方法

在支持 Codex skill 的环境中，直接点名或引用这个 skill：

```text
[$vibe-coding-prd] 帮我把这个 PRD 转成适合 Codex 开发的 Vibe Coding PRD：<文档链接或正文>
```

也可以这样用：

```text
使用 vibe-coding-prd，把下面的需求整理成给 Claude Code 的开发 PRD：

我想做一个内部知识库问答系统，支持上传文档、检索、问答、引用来源和管理员审核。
```

如果输入是飞书/ Lark 文档链接，skill 会要求先读取文档内容，再判断输入类型并提取需求。若文档无法读取，需要粘贴正文或开放访问权限。

### 推荐输入

为了生成质量更高，建议至少提供：

- 产品或功能名称。
- 目标用户。
- 使用场景。
- 要解决的痛点。
- 期望产品形态，例如 Web 应用、移动端、脚本、插件、后台系统、AI Agent。
- 已有 PRD、飞书文档、会议纪要、竞品分析或功能清单。

### 输出内容

最终会输出一份 Markdown PRD，通常包含：

- 需求定义。
- 功能范围与优先级。
- 技术栈建议。
- 核心界面原型。
- 明细功能设计。
- AI Agent 设计，如果适用。
- 数据与权限。
- 验收标准。
- 不做范围。
- 给 Claude Code / Codex 的实现备注。

## 安装方式

### 方式一：复制到本地 Codex skills 目录

克隆仓库：

```bash
git clone https://github.com/Jachinx-ai/vibecoding-prd-writter.git
```

复制到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills/vibe-coding-prd
cp -R vibecoding-prd-writter/* ~/.codex/skills/vibe-coding-prd/
```

安装后目录结构应类似：

```text
~/.codex/skills/vibe-coding-prd/
  SKILL.md
  agents/
    openai.yaml
```

重启或刷新 Codex 后，即可通过 `vibe-coding-prd` 调用。

### 方式二：直接软链接本地仓库

如果你希望后续 `git pull` 后自动更新 skill，可以使用软链接：

```bash
git clone https://github.com/Jachinx-ai/vibecoding-prd-writter.git ~/skills/vibecoding-prd-writter
mkdir -p ~/.codex/skills
ln -s ~/skills/vibecoding-prd-writter ~/.codex/skills/vibe-coding-prd
```

### 更新

进入本地仓库后拉取最新版本：

```bash
cd ~/skills/vibecoding-prd-writter
git pull
```

如果你使用复制安装方式，更新后需要重新复制文件到 `~/.codex/skills/vibe-coding-prd/`。

## 注意事项

- 默认输出中文 PRD，除非用户明确要求其他语言。
- 如果用户、场景、痛点或产品形态不明确，skill 会先追问再生成。
- 如果输入包含飞书/ Lark 链接，需要当前环境具备读取该文档的权限。
- 生成的 PRD 偏“实现说明”，不是市场/商业方案。
- 仓库名目前为 `vibecoding-prd-writter`，其中 `writter` 保留了原始命名。

