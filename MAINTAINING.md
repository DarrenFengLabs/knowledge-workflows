# 维护说明

写给改这个仓库的人。只用 skill 的话不用读。

## 维护 skill

- 只改 `skills/` 下的正本；`.agents/skills/` 与 `.claude/skills/` 是指向正本的符号链接。
- SKILL.md frontmatter 只用 Agent Skills 通用字段（`name`、`description`，必要时 `license`、`compatibility`、`metadata`、`allowed-tools`）。某个智能体的专属字段不写进正本：只认通用字段的渠道（如上传到 claude.ai 或 Skills API）会报错。
- 脚本只做结果确定、可重复的事：获取、抽取、统计、切块、拼装、检查、命名写入。断句、纠错、认人、翻译、画重点由模型完成，再由检查脚本核对“确实整理过”。用正则替换代替语言整理，会让字数和段落检查全部通过而质量很差（2026-09-29 那批文字稿就是这样）。
- 规则写清目标、约束和理由；少用堆叠的粗体和“必须/绝不”，强调留给确实反复出错的规则。事实纪律、写表确认与备份回读是交付标准，任何时候都不删。
- SKILL.md 保持在 500 行内；任何时候都适用的规则放在前面，细节放 `references/`。批量流程里每个角色只读自己的说明文件，单个说明文件控制在约 150 行内。
- `references/lark-auth.md` 在 `fulltext-clip`、`model-table`、`clip-archive` 各有一份，除开头一句、“申请哪些权限”里的清单及说明、二维码存放目录外保持一致；改一处同步另外两处。
- `fulltext-clip/scripts/check_clip.py` 里的强调标记检查与 `notes-with-media/scripts/check_format.py` 同源，改一处同步另一处。
- `fulltext-clip` 双语稿英文原文的灰色字写法（`<span style="color:#8f959e">`，见 `references/write.md`）与 `clip-archive/scripts/archive_to_lark.py` 的 `GRAY_OPEN` 同源，改一处同步另一处：上传核对只比文字，两边对不上时灰色会丢，核对却照样通过。
- skill 产出里的 emoji（文件名前缀、小节标记、表里的标记）改了，同步主库《🏛️个人系统规范2.1》的 4.6「emoji」：用户 emoji 的默认用法只在那一节维护。
- 改完默认不跑模型回归（派子代理重跑样例、整篇对比、盲评）：2026-11-24 用户定，这类测试花费不小，对结论帮助不大。先做不花模型额度的检查：脚本用造的数据测，检查脚本照跑（`notes-with-media` 用 `scripts/check_format.py` 对比改前改后的违规数与斜体、金句、表格数），再逐条对照改前改后的文件，确认没丢规则、每条只写一处。确实需要拿样例跑时，只抽一小块，先说花费、等用户点头；样例清单在 `.local/samples.md`。

## 发布

- GitHub 上的 `main` 只放发布版，陌生人克隆到的就是它；日常改动提交在 `dev`，也推到 GitHub。
- 发版前在干净克隆里试装一次：从 `dev` 克隆到临时目录，不带 `.local/`，用系统自带的 Python（macOS 上是 3.9）照 README 的快速上手把不花模型额度的部分跑一遍，再跑各 skill 的测试。作者本机的 Python 和私人配置会掩盖陌生人才碰得到的问题：v0.1.0 发布前，就是这样查出系统自带的 Python 打不开返回 308 跳转的网站。
- 发一版：`dev` 上的检查都过了（见上一节），干净克隆试装也过了（见上一条）→ 在 `CHANGELOG.md` 写这一版改了什么、使用者要注意什么 → 把 `dev` 快进合并进 `main` → 打 tag `vX.Y.Z` → 推送 `main`、`dev` 和 tag。推送前问作者。
- 版本号：0.x 阶段，加功能或改了用法升第二位，只修问题升第三位。
