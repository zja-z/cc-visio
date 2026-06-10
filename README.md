# CC-Visio

> Claude Code 版 Visio 科研绘图工具 —— 把论文图想法 / 截图 / 草图变成真正可编辑的 Microsoft Visio `.vsdx`

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange)](https://claude.ai/code)
[![Visio](https://img.shields.io/badge/Microsoft-Visio-3955A3)](https://www.microsoft.com/en-us/microsoft-365/visio/flowchart-software)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB)](https://www.python.org/)

**CC-Visio** 改编自 [Auto-Visio-Helper](https://github.com/0Antique/Auto-Visio-Helper)，将原 Codex Skill 迁移为 Claude Code 原生指令集。核心思路不变：AI 先生成可检查的 JSON 绘图规范，再调用本地 Microsoft Visio 自动生成可编辑的 `.vsdx` 文件，并导出 `.png` 预览供迭代确认。

## 缘起

[Auto-Visio-Helper](https://github.com/0Antique/Auto-Visio-Helper) 是一个出色的 Codex Visio 科研绘图 Skill。本项目将其适配为 Claude Code 格式，让 Claude Code 用户也能享受同样的可编辑 Visio 绘图体验。

**与源项目的差异：**
- 去掉 Codex 专属格式（`SKILL.md`, `agents/openai.yaml`）
- 核心指令整合到 `CLAUDE.md`，Claude Code 自动加载
- 保留完整的渲染脚本和参考资料
- 保持与上游 JSON 绘图规范兼容

## 亮点

- **可编辑优先**：最终产物是 Visio 形状、连接线、文本框、图层和命名对象，不是一张扁平截图
- **先规划再绘图**：先生成 JSON drawing spec，确认布局、风格、元素和导出格式后再渲染
- **适合科研图**：内置模型结构图、方法流程图、系统架构图、实验流程图、概念图、时序图等绘图模式
- **支持参考图复现**：可根据论文截图、PPT 截图、手绘草图重绘为可编辑 Visio 图
- **本地 Visio 自动化**：通过 `scripts/render_visio.py` 调用 Microsoft Visio COM 自动化生成 `.vsdx`

## 快速安装

```powershell
git clone https://github.com/zja-z/cc-visio.git
```

将 `CLAUDE.md` 放到你的项目目录中（或在现有 CLAUDE.md 中引用本仓库的指令）。

### 依赖

```powershell
pip install pywin32
```

需要 **Windows** + **Microsoft Visio**（桌面版）。

## 使用方式

在 Claude Code 中直接描述需求即可，CLAUDE.md 会自动激活 Visio 绘图工作流。例如：

```
帮我画一张 YOLO11 害虫检测方法的可编辑 Visio 图。
包含数据预处理、主干网络、特征融合、检测头、损失函数和预测输出。
先给出 JSON 绘图规范，确认后生成 .vsdx。
```

### 脚本用法

校验 spec：
```powershell
python scripts/render_visio.py spec.json --dry-run
```

渲染：
```powershell
python scripts/render_visio.py spec.json --output output/figure.vsdx --export-png output/figure.png
```

## 工作流

```
自然语言需求 / 参考图片
    → 分析图类型与布局
    → 生成 JSON drawing spec
    → 用户确认结构、风格与导出格式
    → 本地 Visio 渲染 .vsdx
    → 导出 PNG 预览
    → 检查并迭代
```

## 项目结构

```
cc-visio/
├── CLAUDE.md                 # Claude Code 指令入口
├── scripts/
│   └── render_visio.py       # Visio COM 自动化渲染
├── references/
│   ├── diagram_types.md      # 图表类型参考
│   ├── drawing_spec.md       # JSON 绘图规范
│   ├── style_guide.md        # 样式指南
│   └── visio_automation.md   # Visio 自动化说明
└── assets/                   # 示例图片
```

## 致谢

本项目改编自 **[0Antique/Auto-Visio-Helper](https://github.com/0Antique/Auto-Visio-Helper)**，感谢原作者的开源贡献。

## License

MIT © 遵循源项目协议
