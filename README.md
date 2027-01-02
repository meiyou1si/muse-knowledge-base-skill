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
- **Formal written language** — colloquial questions are rewritten into formal, textbook-style entries without changing their meaning; the rule text itself is likewise written in formal language.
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

- 知识性问题自动总结入库，静默进行，不打扰正常对话
- 条目按科目分类、按章节顺序排列，每门科目独立成页
- 条目设★提问条目与☆补充条目两种标记，并可按标记筛选；补充条目仅在用户提供参考资料时方可入库，未提供资料时仅将提问知识点入库，并以提问内容为优先依据；所问知识点已有补充条目时，应修订该条目使其与提问相契合，并改标为★
- 知识点适合出题的，在同一条目内配置例题、答案与简要解析
- 搜索范围包括标题、正文与例题，并可按「带例题」筛选
- 公式采用原生 MathML 教科书排版，不引入大字体包
- 碎片化提问作系统化整理；口语化提问改写为规范书面语言，规则文本本身亦须编纂为规范书面语言
- 内容来源以参考资料为首要依据；无参考资料时检索权威资料总结，并标注来源
- 入库前查重并适度合并：同主题细节并入既有条目，不同主题不得强行合并，每条条目只阐述一个主题；条目可标记掌握程度
- 条目版式结论先行，采用短段落与分点表述；正文不超过 900 字、单段不超过 200 字、例题不超过 2 道，超出上限按主题拆分
- 目录中可删除整科，点击后仅弹出是否确认，不要求输入科目名
- 建库或更新后，应按实际操作路径完整自测，再向用户汇报

## Related project

Want a standalone web, desktop, MCP, and browser-extension version instead of a Muse Space? See [ai-knowledge-base](https://github.com/meiyou1si/ai-knowledge-base).

## Keywords

Muse skill, Muse skills, Meta Muse, personal AI agent, personal knowledge base, study notes, exam preparation, automatic note-taking, chapter-organized notes, worked examples, 知识点总结库， 学习笔记， 期末复习， 自动入库

## License

MIT
