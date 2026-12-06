---
name: kill-ai-slop
description: >-
  Remove AI slop ("去 AI 味") from slides (PPTX), reports, charts, diagrams, memos,
  and summaries so they read like concise, natural human writing without losing
  factual accuracy or data boundaries. Use whenever the user says copy feels like
  AI slop, hard to read, overly verbose/jargony, or asks to polish/simplify wording
  for a real human audience (e.g., Mentor Sync, team update, executive deck).
metadata:
  author: Guanys-dar
  co-authored-by: Gemini
  version: "1.0.0"
---

# Kill AI Slop

Keep the layout and facts; rewrite the wording so it sounds like a sharp human speaking directly to the audience—not an LLM filling out a consultant template.

## 1. Spot the 6 Symptoms of AI Slop

Audit every title, card, bullet, footnote, table cell, and embedded chart label for these patterns:

1. **造词与黑话堆砌（Jargon Inflation）**
   - 自造四字词、空泛大词和咨询腔：`分治铁律`、`生态物种对位`、`正交五字段`、`精准切入靶点`、`内部最高杠杆`、`双轨停止线`、`核心抓手`、`赋能闭环`、`冻结交付`。
   - **治法**：换成日常开会会直接说出口的大白话（如“流量和变现分开看”“先分类再选对标指标”“直接打在竞品痛点上”）。
2. **提示词与元信息泄露（Prompt / Meta Leakage）**
   - 把写作要求或内部流程名印到成品里：`核心结论（≤ 3 句）`、`本轮经验参考`、`Playbook v3.0 升级交付`、`红线硬约束`、`硬校验门禁`。
   - **治法**：直接删掉元说明，只留读者需要看的内容（比如直接写 `核心结论`）。
3. **机械四字加粗前缀（Bold-Prefix Padding）**
   - 每条 bullet 强行配一个冒号小标题：`● 大盘分化：…`、`● 驱动结构：…`、`● 口径边界：…`。
   - **治法**：除非是在对比完全不同的实体，否则删掉小标题，直接用完整自然的一句话把事说清楚。
4. **塞满焦虑与装饰性堆料（Filler & Widget Bloat）**
   - 封面硬塞 4 个指标卡片、一个句子塞 3 层括号和 5 个限定从句、把报告目录和副标题重复写三遍。
   - **治法**：先做减法。封面只留标题、2–3 条核心工作、清晰目录；正文每句只讲一个意思，次要限定挪到页脚小字。
5. **漏改图表与流程图文案（Chart-Copy Slop）**
   - 正文改干净了，但嵌入的 matplotlib / SVG 图表标题、图例、坐标轴、流程图节点里还全是黑话。
   - **治法**：图表脚本和 PPT/文档正文必须同步重写并重新出图。
6. **审计日志口吻（Audit-Log Tone vs. Human Speaker）**
   - 把给导师/同事看的内容写成了“防追责的免责说明书”，主干结论被一堆括号和定语淹没。
   - **治法**：结论句只讲干货；必要的数据边界用一句大白话单独点出或放页脚。

---

## 2. Five-Step De-Slop Workflow

1. **锚定听众与使用场景**
   - 明确受众是谁（Mentor 1:1、团队周会、对外分享）以及阅读方式（口头投屏 vs. 离线阅读）。
   - 如果用户给了口吻示例（哪怕只有一页封面），严格对齐该示例的极简程度与语感，贯穿全篇。
2. **先做减法，再改措辞**
   - 保留干净的视觉模板与核心数字；删掉凑数卡片、重复副标题、无意义徽章和多余修饰语。
   - 删完后信息密度应明显下降、留白增加，但核心数字与判断一条不少。
3. **逐页把黑话翻译成人话**
   - 按「主语 + 动作 + 关键数字 + 结论」直给，去掉空洞名词化表达。
   - 控制单条结论在一行到一行半以内，避免出现“只多出两三个字换行”的孤字尾巴。
4. **同步清洗图表与表格**
   - 检查每张图的标题、坐标轴、图例、气泡标注和流程图方框，一起替换成自然表达并重新渲染。
5. **双底线验收（事实 + 朗读 + 视觉）**
   - **事实底线（不简化出错）**：去 AI 味绝不等于删掉关键数据边界或夸大归因（例如 `广告访问 ≠ 付费订阅`、私测功能与已上线工具区分、数据截止窗口、未核实数据注明来源）。把边界改写成一句顺口的大白话即可。
   - **出声朗读测试**：把每页标题和结论默念一遍——“开会时我会原话这么讲吗？”只要拗口或喘不过气，继续删改。
   - **视觉复查**：若是 PPT/PDF，重新导出并逐页检查图像，确认无文字溢出、无遮挡、无孤字换行。

---

## 3. Concrete Before → After Reference

| 场景 | AI Slop（改前） | 自然人话（改后） |
| :--- | :--- | :--- |
| **封面页** | 副标题 + 4 个深色指标卡 + 完整校验声明 + 长目录条 | 标题 `Q3 竞品周报` + 2 条核心工作 + 极简 3 段目录 |
| **页标题** | `Round 1 总览：6 域名窗口日均访问分化，增长由非投放主导` | `11 月 6 个核心竞品流量对比：增长主要来自自然流量` |
| **结论框标题** | `核心结论（≤ 3 句）` | `核心结论` |
| **结论写法** | `● 精准切入靶点：高一次成功率的局部可控编辑与后期工作流集成，正是团队用体验代差切入高复购场景的最佳窗口。` | `如果我们把局部编辑的一致性和一次成功率做好，正好打在竞品最痛的地方。` |
| **方法论表述** | `底层商业公式与「分治铁律」` / `四类生态物种对位` | `流量和变现分开看，不同产品用不同尺子` |
| **流程图节点** | `3. QA & Forensics：强制脚本校验 (exit=0) / 查泛化水分 / 标注 [L1/L2/L3/S]` | `3. 校验与去水：脚本自动核对数据 / 排查刷量与统计水分 / 标清来源可信度` |
| **行动项标题** | `拍板事项 ① · 自诊轨：内部最小 SQL 核查单` | `① 内部诊断：拉数据看上次改版后的留存变化` |
| **数据边界** | `口径边界：Similarweb 仅反映含发布日前天数的整站窗口估算值，Paid Ads 不直接等同付费订阅转化。` | `注：Similarweb 是含发布日前几天的整站估算值，广告访问不等于付费订阅。` |

---

*Co-authored with Gemini.*
