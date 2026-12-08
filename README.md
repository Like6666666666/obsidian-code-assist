## Installation & Usage

1. Copy `main.js`, `manifest.json` and `styles.css` into `<vault>/.obsidian/plugins/ob-code-assist/`.
2. Restart Obsidian and enable **Code Assist** in Settings → Community plugins.
3. Every code block gets a small toolbar (copy / download / fold). Use the command palette for inserting snippets (`;;` triggers inline completion), wrapping a selection in a fenced block, cleaning code copied from web pages, or turning a selection into a code note.

The optional AI explanation is off by default and only talks to an Ollama endpoint you configure; no API keys are bundled.

# 代码辅助 Code Assist

写代码笔记时少做重复动作：复制、下载、折叠、清洗、包成代码块、把选中代码直接变成一篇笔记。

Obsidian plugin: code block toolbar, snippet library with `;;` completion, selection wrapping, invisible-character cleaning, snippet-to-note, optional local Ollama explanation.

## 功能

- **代码块工具条**：每个代码块右上角出现「复制 / 下载 / 折叠」，长块可折叠（默认 30 行）
- **片段库**：命令面板搜「插入代码片段」，输入 `;;` 触发内联补全
- **选区包代码块**：选中文本一键包成 ```` ``` ````，自动识别语言
- **清洗代码块**：去掉零宽字符、NBSP、全角空格、中文引号逗号，修好从网页复制来的代码
- **生成代码笔记**：选中一段代码 + 一句话说明，直接落成 `代码/标题.md`
- **AI 解释**：可选，指向本地 Ollama（默认 `http://10.204.0.169:11434`，模型 `qwen2.5:7b`），不发公网

## 命令

插入代码片段 / 选区包成代码块 / 复制当前代码块 / 清洗当前代码块 / 设置代码块语言 / 生成代码笔记 / AI 解释选中代码 / 从文件插入代码

## 设置

工具条开关、是否允许下载、折叠阈值、默认语言、代码笔记目录、AI 开关与端点模型。

## 安装

手动：把 `main.js`、`manifest.json`、`styles.css` 放进 `<仓库>/.obsidian/plugins/ob-code-assist/`，重启 Obsidian 后启用。

## 配套

- `ob-office-hub`：面板里的「代码助手」区块调用本插件命令
- `ob-fixed-templates`：代码笔记模板
- `ob-web-clipper`：网页剪藏

完整仓库：https://github.com/Like6666666666/obsidian-office-toolkit

## 许可

MIT
