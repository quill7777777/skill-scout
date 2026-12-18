# SkillScout · 技能猎手

找到一个热门 skill 之后，你还得知道它会读什么、能不能装、装完怎么用，以及它和已有技能会不会抢同一个任务。

[一条命令安装](#install-cn) · [三次走查](#examples-cn) · [验收记录](REPORT.md) · [English](#english)

## 和 find-skills 有哪些区别？

下面按两份技能说明比较。[上游版本](https://github.com/vercel-labs/skills/blob/48f4d097ff5bf9692d28d728c345356aecf85c25/skills/find-skills/SKILL.md)也会先查榜、核对热度和来源，并排除普通 how-to 问题。底层 CLI 另有自己的安全检查。

| 场景 | find-skills | SkillScout |
| --- | --- | --- |
| 找候选 | 英文说明，按需搜索 | 中英触发，查榜后双语各搜一轮，按来源去重并核对目录更新时间 |
| 判断能否安装 | 关注来源、安装量和仓库 star | 还要通读内容、扫描脚本、解释外联与权限，红级拦截 |
| 确认范围 | 示例带 `-g -y` | 在运行命令前确认版本、agent 和范围，默认项目级 |
| 上手 | 介绍用途与安装方式 | 给正反触发、两道练习，检查项目与全局重叠 |
| 维护 | 提及更新命令 | 盘点、复审更新、指定范围卸载，操作后核验 |
| 没有合适结果 | 提议直接协助或初始化 | 给可改写的最小 SKILL.md 和输入输出边界 |

<a id="install-cn"></a>
## 一条命令安装

需要 Node.js 和 npx。离线审计只需 Python 3.9+。先检查解压后的 [SKILL.md](SKILL.md) 和[脚本](scripts/audit-skill.py)。将解压出的 `skill-scout/` 放在目标项目的同级目录，在项目内执行：

```sh
npx skills add ../skill-scout --skill skill-scout -p -a codex --copy
```

用其他客户端时替换 `codex`。agent 环境可能自动完成安装，请在运行前确定范围。若客户端没有立即显示技能，刷新技能列表或新开会话。

若按 `quill7777777/skill-scout` 公开发布，核对远程内容后可用 `npx skills add quill7777777/skill-scout --skill skill-scout -p`。此命令是发布模板。当前验收使用本地目录。

<a id="examples-cn"></a>
## 三次走查

| 试着这样问 | 你会得到什么 |
| --- | --- |
| [“给书店做预约页，有能帮我定排版的技能吗？先别装。”](examples/01-find.md) | 两轮实搜均找到 anthropics/skills 下的 frontend-design。列出来源、安装量、目录提交、审查证据和可选命令。 |
| [“这个笔记技能要求交出凭据，可以装吗？”](examples/02-block.md) | 用内置恶意样本复现拦截。定位无扩展名的辅助脚本，解释可能损失，给出安全替代。 |
| [“教我用刚装的 frontend-design，检查会不会冲突。”](examples/03-teach.md) | 从实测清单判定范围，给两道可直接复制的练习和预期结果。 |

## 看懂审计报告

从本仓库根目录运行。将第二行路径换成待审技能目录，确保目录中有 SKILL.md。

```sh
python3 -I scripts/audit-skill.py --self-test
python3 -I scripts/audit-skill.py ../frontend-design
```

这是公开样本的实际输出。

```text
YELLOW 黄 | files=2 | findings=1 | coverage=complete
  YELLOW 黄 NETWORK  SKILL.md:65
URLs (literal / 字面链接，首次出现)
  http://www.apache.org/licenses/  LICENSE.txt:4
```

第 65 行提到 webhook，是界面措辞示范。链接来自许可证。通读这份快照后，没有发现对应的外发操作。[报告](REPORT.md#public-sample)列出了来源、校验值和复核依据。

| 状态 | 如何处理 |
| --- | --- |
| 绿 0 | 未命中规则，继续人工阅读 |
| 黄 1 | 核对外联、依赖与权限。无法解释或覆盖不完整时暂停 |
| 红 2 | 停止安装，说明位置和后果 |
| 输入错误 3 | 检查本地目录。命令行语法错误由 argparse 单独报错 |

## 常见问题

**它会自动帮我装吗？** 不会。用户同意具体版本和范围后才执行。CLI 在部分 agent 环境会自动继续，因此确认发生在运行命令之前。

**扫描器会上传代码吗？** 扫描只读本地文本，不运行候选脚本，也不发请求。查榜、搜索和下载工具等独立步骤可能联网。报告不回显源码，URL 会去掉用户信息、查询串和片段，分享前仍要检查文件名、路径和域名。

**绿色就能放心吗？** 静态规则可能误报，也会漏掉动态地址、混淆及远程依赖。根目录的 Git 元数据不在扫描范围。跳过文件会标为 incomplete。未完成人工审查就不安装。

**如何更新或卸载？** 先让它“盘点项目和全局技能，只列出有重叠的项”。确认来源与本地改动后，复审新版再更新，或指定名称和范围卸载。用本地副本安装时保留源目录，更新时重新提供已审版本。

<a id="english"></a>
## English

A popular skill can still raise practical questions about file access, setup, first use and overlap with your existing tools.

### How SkillScout compares

| Task | find-skills | SkillScout |
| --- | --- | --- |
| Discovery | English guidance, leaderboard and optional search | Chinese and English queries, upstream identity and directory history |
| Review | Popularity and source checks | Mandatory reading, local static scan and a red-level stop |
| Installation | Example uses global scope and skipped prompts | Explicit consent before invoking the CLI, project scope by default |
| First use | Purpose and setup | Trigger, counterexample, two exercises and an overlap check |
| Maintenance | Mentions updates | Inventory, review of changes, scoped removal and verification |

Both skip ordinary how-to requests. See the [comparison snapshot](REPORT.md) for scope and limitations.

### Install in one command

Inspect the extracted files first. Place the `skill-scout` folder next to your project. From the project directory, run the following with Node.js and npx available.

```sh
npx skills add ../skill-scout --skill skill-scout -p -a codex --copy
```

Change the agent name if needed. Some environments do not prompt. Confirm your intended scope before execution. Local installation was tested. The proposed GitHub source is pending publication.

### Try it

- [“Find a skill for a bookshop reservation page. Show the evidence and stop before installation.”](examples/01-find.md) Both searches returned anthropics/skills@frontend-design.
- [“Audit this note-taking skill before setup.”](examples/02-block.md) Reproduce a blocked installation using inert test data.
- [“Teach me frontend-design and check for overlap.”](examples/03-teach.md) See two prompts with expected outcomes and a real inventory check.

### Audit example

Run `python3 -I scripts/audit-skill.py ../frontend-design` with Python 3.9+ from the SkillScout directory. Run `python3 -I scripts/audit-skill.py --self-test` to reproduce the test cases without a download.

```text
YELLOW 黄 | files=2 | findings=1 | coverage=complete
  YELLOW 黄 NETWORK  SKILL.md:65
URLs (literal / 字面链接，首次出现)
  http://www.apache.org/licenses/  LICENSE.txt:4
```

The word “webhook” appeared in a writing example. The URL came from the license. Review found no corresponding network operation in that snapshot.

### FAQ

**Can the scanner approve an installation?** No. Green (0) still requires reading the files. Yellow (1) calls for investigation. Red (2) stops installation. Invalid input (3) and incomplete coverage block approval. Syntax errors use argparse conventions.

**Does it send my code anywhere?** The scanner is offline and uses only the Python standard library. Online discovery and package tools make separate requests. Review paths and URL components before sharing output.

**How do I maintain a local copy?** Keep the reviewed source directory. Compare revisions and review the replacement before reinstalling. Ask for a project and global inventory before updating or removing anything.

[MIT](LICENSE) · quill7777777
