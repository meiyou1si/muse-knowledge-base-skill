# Muse 知识点总结库 Skill

一个给 [Muse](https://muse.ai) 的 skill：装上之后，你的 Muse 会自动为你建一个长期个人知识库。

A Muse skill that builds a long-term personal knowledge base Space for you: every knowledge question you ask is silently summarized, organized by subject and chapter, and stored for review.

![界面截图](docs/screenshot.png)

## 效果

- 你问知识点，Muse 按固定规则系统化总结、自动归类入库，静默进行不打扰聊天
- 分科目、按章节目录排序，每科单独一个页面，目录冻结，顶部搜索
- ★ 我问过的 / ☆ AI 补充重点，两种标记可筛选
- 适合出题的知识点在同一条目内配例题、答案和简要解析，可筛选「带例题」，搜索也能搜到例题
- 公式教科书排版（原生 MathML，不乱码）
- 目录中可删除整科，只弹确认、不输入科目名；建库和更新后按实际点击路径自测再汇报
- 碎片问题自动系统化整理，口语化提问转规范书面语言
- 有参考资料以参考资料为准，没有的查权威资料并标注来源
- 长期使用，不只服务某次考试，科目可随时新建
- 入库前查重合并，不产生重复条目；可标记还不熟/已掌握
- 库是私密的，内容不外传

## 安装

把 `SKILL.md` 放到你的 Muse 的 `~/workspace/custom-skills/muse-knowledge-base/SKILL.md`，或直接对 Muse 说：

> 学习这个 skill：https://github.com/meiyou1si/muse-knowledge-base-skill

学习前 Muse 会先检查、再向你确认。确认后它会建好知识库，之后问知识点自动入库。

## 许可

MIT
