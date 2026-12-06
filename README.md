# kill-ai-slop

[![Built with Gemini](https://img.shields.io/badge/Built%20with-Gemini-4285F4?logo=googlegemini&logoColor=white)](https://gemini.google.com/)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-111111)](https://agentskills.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

一个给 AI Coding / Writing Agent 用的「去 AI 味」Skill。  
保留版式、事实与数据边界，把 PPT、周报、图表标注、流程图和汇报材料里的黑话、元信息泄露和咨询腔，改回正常人开会时说的话。

An Agent Skill that strips AI slop from slides (PPTX), reports, memos, charts, and diagrams—keeping every fact and data caveat intact while making the copy read like a sharp human wrote it.

---

## 安装 / Install

### 1. Skills CLI（推荐，通用支持 Antigravity / Gemini CLI / Claude Code / Codex / Cursor）

```bash
npx skills add Guanys-dar/kill-ai-slop
```

### 2. 手动安装到 Antigravity / Gemini

作为单个 Skill 安装：

```bash
mkdir -p ~/.gemini/config/skills/kill-ai-slop
curl -fsSL https://raw.githubusercontent.com/Guanys-dar/kill-ai-slop/main/skills/kill-ai-slop/SKILL.md \
  -o ~/.gemini/config/skills/kill-ai-slop/SKILL.md
```

或作为 Antigravity Plugin 整包克隆：

```bash
git clone https://github.com/Guanys-dar/kill-ai-slop.git ~/.gemini/config/plugins/kill-ai-slop
```

---

## 怎么用 / Usage

装好之后，直接对 Agent 触发 `/kill-ai-slop`，或在自然语言里说：

- “这份 PPT 太像 AI 写的了，帮我去去 AI 味，图里的文字也一起改。”
- “把这篇周报改得像人话，数字和口径边界一条都不能少。”
- “De-slop this deck for a 15-minute team sync.”

---

## 它治哪 6 种 AI 味？

1. **造词与黑话堆砌**：删掉自造四字词和咨询腔（`分治铁律`、`精准切入靶点`、`核心抓手`、`赋能闭环`），换成开会直接出口的大白话。
2. **提示词与元信息泄露**：把误印进正文的要求删掉（如 `核心结论（≤ 3 句）`、`硬校验门禁`、`Playbook v3.0 升级交付`）。
3. **机械四字加粗前缀**：去掉每条 bullet 前硬塞的 `● 大盘分化：`、`● 驱动结构：`，用完整的一句话直接把事讲清。
4. **塞满焦虑与装饰堆料**：先做减法，删掉封面凑数卡片、重复副标题和三层套娃括号，留出呼吸感。
5. **漏改图表与流程图**：正文改完，同步改掉 matplotlib / SVG 图表标题、图例、坐标轴和流程图节点里的黑话并重新出图。
6. **审计日志口吻**：把防追责式的免责长句拆开——结论句只讲干货，数据边界单独一句写清或放到页脚。

---

## 改前 vs. 改后 / Before → After

| 场景 | 改前（AI Slop） | 改后（自然人话） |
| :--- | :--- | :--- |
| **页标题** | `Round 1 总览：6 域名窗口日均访问分化，增长由非投放主导` | `11 月 6 个核心竞品流量对比：增长主要来自自然流量` |
| **结论框标题** | `核心结论（≤ 3 句）` | `核心结论` |
| **结论写法** | `● 精准切入靶点：高一次成功率的局部可控编辑与后期工作流集成，正是团队用体验代差切入高复购场景的最佳窗口。` | `如果我们把局部编辑的一致性和一次成功率做好，正好打在竞品最痛的地方。` |
| **方法论** | `底层商业公式与「分治铁律」` / `四类生态物种对位` | `流量和变现分开看，不同产品用不同尺子` |
| **数据边界** | `口径边界：Similarweb 仅反映含发布日前天数的整站窗口估算值，Paid Ads 不直接等同付费订阅转化。` | `注：Similarweb 是含发布日前几天的整站估算值，广告访问不等于付费订阅。` |

完整规范见 [`skills/kill-ai-slop/SKILL.md`](./skills/kill-ai-slop/SKILL.md)。

---

## 仓库结构 / Repository Layout

```text
kill-ai-slop/
├── plugin.json                    # Antigravity plugin manifest
├── README.md
├── LICENSE
└── skills/
    └── kill-ai-slop/
        └── SKILL.md               # Agent Skill definition
```

---

## 致谢 / Credits

Created by [@Guanys-dar](https://github.com/Guanys-dar) in collaboration with **Gemini** (Google DeepMind / Antigravity).
