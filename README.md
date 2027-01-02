# Muse Knowledge Base Skill

**Turn every study question into a searchable, chapter-organized personal knowledge base inside Muse.**

`muse-knowledge-base-skill` teaches Muse to build a private long-term knowledge base Space for you. After installation, Muse silently turns the knowledge questions you ask into structured study notes, organized by subject and chapter, with formulas, common mistakes, and worked examples where useful.

中文说明：这是一个给 [Muse](https://muse.ai) 的学习知识库 Skill。装上后，你的 Muse 会自动建立长期个人知识库；你平时问的知识点会被系统化总结、按科目和章节归类，并静默入库，方便期末复习和长期积累。

## Install in one sentence

Tell your Muse:

> Learn this skill: https://github.com/meiyou1si/muse-knowledge-base-skill

Muse should inspect the skill first and ask for your confirmation before installing it. After setup, it creates the knowledge base and starts maintaining it automatically.

Manual installation: place `SKILL.md` at:

```text
~/workspace/custom-skills/muse-knowledge-base/SKILL.md
```

## What it does

- **Automatic study notes** — knowledge questions are summarized and saved without interrupting the conversation.
- **Subject and chapter organization** — each subject gets its own page; new subjects can be added at any time.
- **Asked first, supplementary only with materials** — topics you asked about are marked ★ and take priority. Muse adds supplementary points (☆) only when you provide source materials; without materials, only what you ask gets saved. If you ask about a topic that already exists as a supplementary entry, that entry is revised toward your question and re-marked ★.
- **Worked examples** — suitable entries include an example question, answer, and short explanation in the same entry.
- **Search and filters** — search titles, body text, and examples; filter by ★ / ☆ or entries with examples.
- **Textbook-style formulas** — lightweight native MathML rendering for fractions, roots, superscripts, and subscripts.
- **Source-aware notes** — your course materials take priority; otherwise Muse uses authoritative sources and records where the information came from.
- **Merge moderately** — before saving, Muse checks for an existing entry in the same subject, chapter, and topic and folds same-topic details into it instead of creating a fragment. Different topics are never forced into one entry; each entry covers one topic with its own example.
- **Short, scannable entries** — conclusion first, short paragraphs and bullet points, no walls of text. Each entry is capped at 900 characters of body text, 200 characters per paragraph, and at most 2 examples; anything longer is split by topic.
- **Mastery tracking** — mark entries as still unfamiliar or mastered and review weak spots first.
- **Private by default** — the library is built for the individual user and is not published automatically.

## Example workflow

1. You ask Muse a short question while studying, such as why an option premium differs between calls and puts.
2. Muse answers normally in chat.
3. Behind the scenes, it identifies the subject and chapter, checks for an existing entry, and saves or updates a structured note.
4. When the topic is suitable for practice, the entry also gets a worked example with the answer and common mistakes.
5. Later, you open the Space and review by subject, chapter, search, or mastery status.

## Who it is for

- Students preparing for exams who ask many small questions while reviewing
- Muse users who want automatic note-taking without manually copying answers
- Learners building a long-term personal knowledge base across multiple subjects
- Anyone who prefers structured study notes over scattered chat history

## 中文功能概览

- 问知识点自动总结入库，静默进行，不打扰聊天
- 分科目、按章节目录排序，每科单独一个页面
- ★ 我问过的 / ☆ AI 补充重点，两种标记可筛选；补充只在提供资料时做，没提供资料只有问的才入库、优先以问的为主，问到已有补充条目时向问的问题靠拢修改并改标 ★
- 适合出题的知识点在同一条目内配例题、答案和简要解析
- 搜索可搜标题、正文和例题，可筛选「带例题」
- 公式使用原生 MathML 教科书排版，不引入大字体包
- 碎片问题自动系统化整理，口语化提问转规范书面语言
- 有参考资料以参考资料为准，没有的查权威资料并标注来源
- 入库前查重，适度合并：同主题细节并入已有条目，不同主题不硬合并，一条只讲一个主题；可标记还不熟/已掌握
- 条目结论先行、短段落分点，不写长墙；正文不超过 900 字、单段不超过 200 字、例题不超过 2 道，超限按主题拆分
- 目录中可删除整科，只弹确认、不输入科目名
- 建库或更新后按实际点击路径自测，再向用户汇报

## Related project

Want a standalone web, desktop, MCP, and browser-extension version instead of a Muse Space? See [ai-knowledge-base](https://github.com/meiyou1si/ai-knowledge-base).

## Keywords

Muse skill, Muse skills, Meta Muse, personal AI agent, personal knowledge base, study notes, exam preparation, automatic note-taking, chapter-organized notes, worked examples, 知识点总结库， 学习笔记， 期末复习， 自动入库

## License

MIT
