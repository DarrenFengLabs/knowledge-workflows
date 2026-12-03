# 更新记录

`main` 分支上的每个版本都打了 tag。版本号的规则见 [MAINTAINING.md](MAINTAINING.md)「发布」。

## v0.1.0（2026-12-03）

第一个公开版本。

- 包含五个 skill：`fulltext-clip`、`reading-triage`、`notes-with-media` 可以直接用；`model-table`、`clip-archive` 绑定作者的飞书，只供参考。
- 采用 MIT 许可证。
- README 重写：说明是什么、给谁用、和摘要工具与剪藏工具的区别，快速上手只需要 git 和 Python，依赖分成必需和按需。
- `fulltext-clip`：准备脚本能跟随 308 跳转，macOS 自带的 Python 3.9 也能打开这类网站；路径模板里没填的占位符不再被当成路径。
- 项目里没有配置模型表时，`fulltext-clip` 和 `reading-triage` 不再在成品末尾附“拟入表”。
- `notes-with-media`：图片放进 Obsidian 设置里的附件文件夹，不再写死作者库里的文件夹名。
- 作者的维护规则移到 `MAINTAINING.md`，`AGENTS.md` 只留使用 skill 时需要的规则。
