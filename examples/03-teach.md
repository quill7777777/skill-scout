# 走查 3 ｜ 装好以后怎么用

> I installed frontend-design for Codex. How do I trigger it, and will it compete with my other skills?

[第一轮筛选](01-find.md)后，在独立测试项目中用已复核的本地快照验证了安装与清单。下面的练习是教学示范，没有生成或上线书店网站。

```sh
npx skills list --json
npx skills list -g --json
```

实测项目里只有 frontend-design，全局列表为空。复制后的两个文件与源目录一致。在这个隔离环境中，没有发现第二个争用界面设计任务的技能。这个结论只覆盖上述两份清单。

## 给英文用户的答复

**Trigger** — Name `frontend-design` and describe a specific interface, the intended audience and the decision you need. Try “Use frontend-design to rethink the reservation page.” A request to fix a database timeout falls outside its design scope. If the client has cached its skills, start a fresh session and name the skill again.

**Try these two prompts**

1. “Use frontend-design for an independent bookshop’s new-release reservation page. Compare two mobile layouts in text. Explain how each handles a long book title and a sold-out date. Leave files untouched.” Expect two sketches and a layout recommendation.
2. “Use frontend-design to review my reservation form at 360 px. Identify three issues with type size, keyboard focus or error messages. Give a proposed edit and a check for each. Do not apply changes.” Expect three concrete changes with verification steps.

**Overlap** — This test project lists only frontend-design and has an empty global inventory. In a project that also has a UI reviewer, compare the two descriptions. Assign layout exploration to frontend-design and conformance checks to the reviewer. Name the intended skill in each prompt and keep both installed unless you decide otherwise.

## 换成中文时

用“请用 frontend-design 比较预约页布局”触发。数据库超时交给后端排查。第一题让它比较两种手机布局，检查长书名和约满日期。第二题让它逐项检查小屏字号、焦点和错误提示。两题都先看建议，避免直接改文件。

若新装了其他界面技能，重新读取两份清单，比较触发词、输入、输出和写入权限。举例来说，同一张表单可以由一个技能提布局方案，再由另一个技能检查规范。两个技能都想改同一文件时，先规定一个只读。
