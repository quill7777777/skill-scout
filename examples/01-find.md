# 走查 1 ｜ 双语检索与来源核对

> 给独立书店做新书预约页，有能帮我选字体、排版和配色的 skill 吗？先别安装。

**先限定范围。** 需要界面设计指导，目标是当前项目的 Codex。只用概括后的关键词搜索，不传书店资料。2026-12-18 UTC 在 [skills.sh 总榜](https://skills.sh/) 找到同名候选后，执行了两轮搜索。

```sh
npx skills find "前端设计"
npx skills find "frontend design"
```

两轮结果均包含以下记录。显示值已经过 CLI 取整。

```text
anthropics/skills@frontend-design 1.3M installs
└ https://skills.sh/anthropics/skills/frontend-design
```

**排除重名。** 英文结果还出现其他仓库的同名项。按所有者、仓库和子目录锁定 [anthropics/skills 的目标目录](https://github.com/anthropics/skills/tree/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design)。没有审过的同名结果不进入推荐列表。

| 核对项 | 当次可用证据 |
| --- | --- |
| 用途 | 为具体界面制定视觉方案，先比较布局，再检查排版和可用性。不会替书店搭建预约后端。 |
| 热度 | [技能页](https://skills.sh/anthropics/skills/frontend-design)对应的 CLI 安装量约 1.3M。[GitHub API](https://api.github.com/repos/anthropics/skills) 返回仓库级 209,219 stars。两者口径不同。 |
| 维护 | [按目录查到的最近提交](https://github.com/anthropics/skills/commit/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f) 是 2026-09-03 UTC。 |
| 审计 | 黄。完整目录仅有 SKILL.md 和 LICENSE.txt。逐行复核发现第 65 行的 webhook 属于文案示例，许可链接也没有触发请求。无附带脚本。见[原始报告](../REPORT.md#public-sample)。 |

**给用户的回复**

> 可以试用这份 frontend-design。它适合先比较预约页的视觉方案，再决定排版。扫描提示的 webhook 只是界面措辞举例。该技能会指导 agent 编写界面，建议第一次明确要求只出草图。你说了先别安装，我已停在审查结果。

若以后确认要安装，先核对同一份完整快照，假定其目录与项目并列，再从项目内执行下列命令。本例到此为止。[下一次会话的教学](03-teach.md)使用独立测试项目。

```sh
npx skills add ../frontend-design --skill frontend-design -p -a codex --copy
```
