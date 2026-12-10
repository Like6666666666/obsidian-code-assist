## Installation & Usage

1. Copy `main.js`, `manifest.json` and `styles.css` into `<vault>/.obsidian/plugins/ob-code-assist/`.
2. Restart Obsidian and enable **Code Assist** in Settings → Community plugins.
3. Every code block gets a small toolbar (copy / download / fold). Use the command palette for inserting snippets (`;;` triggers inline completion), wrapping a selection in a fenced block, cleaning code copied from web pages, or turning a selection into a code note.
4. **Code completion (new in 1.2.0):** while typing inside a fenced code block a popup offers language keyword templates (JS/TS, Python, Bash, SQL, HTML, CSS, Go, Java/Kotlin/C#, Rust, C/C++), your own snippet library, and identifiers already used in the note. All three sources and the trigger length can be changed in Settings → Code Assist → Code completion; the `Code completion (manual)` command can be bound to Ctrl+Space and also works outside code blocks.

The optional AI explanation is off by default and only talks to an Ollama endpoint you configure; no API keys are bundled.

# 代码辅助 Code Assist

写代码笔记时少做重复动作：复制、下载、折叠、清洗、包成代码块、把选中代码直接变成一篇笔记。

Obsidian plugin: in-editor code completion (keyword templates, snippets, note identifiers), code block toolbar, snippet library with `;;` expansion, selection wrapping, invisible-character cleaning, snippet-to-note, optional local Ollama explanation.

## 功能

- **代码块工具条**：每个代码块右上角出现「复制 / 下载 / 折叠」，长块可折叠（默认 30 行）
- **代码补全（1.2.0 新增）**：在代码块里打字自动弹候选，来源三合一——语言关键字模板（JS/TS、Python、Bash、SQL、HTML、CSS、Go、Java/Kotlin/C#、Rust、C/C++，补完带占位符并停在参数上）、片段库、本篇已出现过的变量名。触发长度/来源可在设置里调；命令「代码补全（手动呼出）」建议绑 Ctrl+Space
- **片段库**：命令面板搜「插入代码片段」，输入 `;;` 触发内联补全（代码块内只插正文，不再套围栏）
- **选区包代码块**：选中文本一键包成 ```` ``` ````，自动识别语言
- **清洗代码块**：去掉零宽字符、NBSP、全角空格、中文引号逗号，修好从网页复制来的代码
- **生成代码笔记**：选中一段代码 + 一句话说明，直接落成 `代码/标题.md`
- **AI 解释**：可选，指向本地 Ollama（默认 `http://10.204.0.169:11434`，模型 `qwen2.5:7b`），不发公网

## 命令

插入代码片段 / 选区包成代码块 / 复制当前代码块 / 清洗当前代码块 / 设置代码块语言 / 生成代码笔记 / AI 解释选中代码 / 从文件插入代码

## 设置

工具条开关、是否允许下载、折叠阈值、默认语言、代码笔记目录、代码补全（开关 / 触发长度 / 候选上限 / 三类来源）、AI 开关与端点模型。

## 安装

手动：把 `main.js`、`manifest.json`、`styles.css` 放进 `<仓库>/.obsidian/plugins/ob-code-assist/`，重启 Obsidian 后启用。

## 配套

- `ob-office-hub`：面板里的「代码助手」区块调用本插件命令
- `ob-fixed-templates`：代码笔记模板
- `ob-web-clipper`：网页剪藏

完整仓库：https://github.com/Like6666666666/obsidian-office-toolkit

## 许可

MIT
