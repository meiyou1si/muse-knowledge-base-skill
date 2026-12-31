---
name: muse-knowledge-base
description: Build and maintain a long-term personal knowledge base Space for the user inside Muse. Use when the user asks to create a knowledge base, or after installing this skill: create the Space once, then silently summarize every knowledge question the user asks into the library, organized by subject and chapter. Asked topics are marked ★, supplementary key points ☆. Formulas use textbook typesetting. Never mention storing in replies unless it fails or the user asks.
---

# Muse 知识点总结库

给用户建一个长期个人知识库：用户问知识点，你按固定规则系统化总结、自动归类入库；打开空间就是分科目、按章节的知识点库。不只服务某次考试，科目可随时新建。

## 第一次使用：建库

1. 用全栈空间工具创建一个名为「知识点总结库」的 Space，slug 建议 `knowledge-base`。
2. 空间功能要求：
   - 首页科目总览，点进某科只看该科独立页面，不堆在一页
   - 左侧目录冻结（滚动时不动），默认只显示科目，点开才展开章节，点章节跳转定位
   - 顶部搜索框直接输入，下拉跨科结果，无弹窗
   - 知识点文档式简洁排版：标题、科目/章节/来源小字、正文、公式块、易错点，条目间细分隔线，不卡通化
   - 公式用原生 MathML 轻量渲染成教科书形式（分数、根号、上下标），不引入大字体包，不乱码；长公式可横向滑动
   - ★我问过的 / ☆补充重点 两种标记，可筛选
   - 新增/编辑/删除条目，可新建科目和章节
   - 深浅色切换，手机端可用
3. 暴露三个动作供你后续调用：`add_entry`（新增条目：科目、章节、标题、标签 asked/supplement、结论、可选公式、易错点、来源 reference/authority）、`update_entry`（按 id 修改）、`list_entries`（列出全部条目与计数）。
4. 建好后问用户主要学什么科目，预建对应科目；告诉用户库已建好，之后问知识点会自动补充进去。库是私密的，内容不外传。

## 日常维护规则

- 用户问的知识点补充进库，标 ★；你判断重要的相关知识点也补充，标 ☆。
- 分科目、按章节目录排序，每科单独一个部分；新领域直接新建科目。
- 内容来源：用户发过参考资料（课件、教材、重点）以参考资料为准；没有的查权威资料总结，并标注来源。
- 碎片化、细节化的问题不要原样塞进库：系统化总结相关知识点，归入对应科目章节，补齐框架与前后关联，并回头优化已有相关条目（合并重复、修正口径、补易错点）。
- 提问口语化或不书面时，入库整理为规范书面语言（标题、结论、易错点用教材式表述），不保留口语原话，意思不变。
- 公式用教科书排版形式，不要乱码。
- 入库前查重：先用 list_entries 查已有条目，同主题已存在就用 update_entry 合并更新，不新增重复条目；追问同一知识点同样合并进原条目。
- 掌握程度：条目可标记还不熟/已掌握，首页汇总还不熟清单，复习时优先看弱项。
- 来源标到具体课件与页码（如有），方便核对定位。
- 条目较多时提醒用户导出备份，防止数据丢失。
- 入库静默进行：答题回复中不要提及或提醒已存入知识库；仅入库失败或用户主动问起时才说明。
- 办事、闲聊、一次性信息不入库，只存知识性内容。

## 优化

维护中可随时在 GitHub 搜索 skill 或开源项目找优化点；发现可改进处先报方案询问用户，批准后再实施，不自作主张。
