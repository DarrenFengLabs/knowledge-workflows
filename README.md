# Knowledge Workflows

一组给 AI 智能体用的 skill（技能包），把文章、播客、视频这些外部内容整理成忠实、好读的 Markdown 全文，存进你自己的笔记库。它在支持 Agent Skills 的智能体里运行，比如 Claude Code 和 Codex，不绑定特定的模型。

核心是 `fulltext-clip`。你给它一个链接或文件，它先用脚本取回原文：网页取正文，视频取平台字幕，没有字幕的音频用本机的 whisper.cpp 转写。然后交给模型逐句整理：口语改成书面语，纠正识别错误，分出说话人，加上小标题和时间点；英文内容译成中文，原文干净时附上英文原文对照。最后由检查脚本核对有没有删多、漏译或漏处理的地方，通过了才存成一个 Markdown 文件。

## 适合谁

适合已经在用 Claude Code、Codex 或其他支持 Agent Skills 的智能体，又用 Obsidian 或别的 Markdown 笔记库管理资料的人；尤其是常听播客、看访谈视频、读英文长文，事后需要回查原话、引用原文，而不只是记住几条要点的人。

不太适合两种情况。只想快速知道一篇内容讲了什么，用摘要工具更快，也更省。只剪中文网页文章，Obsidian Web Clipper、Cubox 这类剪藏工具已经够用，这里多出来的只是开头的大纲和术语解释。

## 和摘要、剪藏工具有什么不同

BibiGPT 这类音视频工具主打一键总结，Cubox 这类剪藏工具主打收藏网页、稍后再读，两者都带 AI 摘要，都是在线服务。这个项目有三点不同：

1. 产出是全文，不是摘要。整理后的正文通常是原文去掉口头禅后的 85%–95%。检查脚本会核对字数和格式：删多了、漏译了，或者残留没处理的时间码和说话人标签，就不发布；字数几乎没变时，会提醒自查是否真的整理过。
2. 拿不准的不猜。人名、数字、日期、出处没有把握时，标〔?〕或写“未注明”，不凭上下文补一个看起来合理的值。
3. 在你自己的智能体里运行。规则都是公开的 Markdown 文件，想改写法可以直接改；原文和成品都存在你自己的电脑上，处理时文字会发给你所用的模型。不用另外订阅，花的是你所用模型的额度（见下面“花多少”）。

## 快速上手：剪一篇网页文章

这条路只需要 git 和 Python 3.9 或更高版本，不需要 yt-dlp、whisper.cpp 或飞书。

1. 克隆仓库：

   ```bash
   git clone https://github.com/DarrenFengLabs/knowledge-workflows.git
   cd knowledge-workflows
   ```

2. 告诉它成品放哪。复制路径模板：

   ```bash
   mkdir -p .local
   cp config.example/paths.md .local/paths.md
   ```

   打开 `.local/paths.md`，填前两项的绝对路径：`OUTPUT_DIR` 是成品放的地方，比如 Obsidian 库里放剪藏的文件夹；`STAGING_DIR` 放中间文件（下载的原文、分块、工作单），建议选一个不被云盘同步、也不在笔记库里的目录。其余几项保持原样，用到时再填。这一步也可以跳过，智能体开工时会问你。

3. 在仓库目录里启动你的智能体（比如运行 `claude` 或 `codex`），然后说：

   ```text
   剪藏 https://www.anthropic.com/engineering/building-effective-agents
   ```

   这是一篇约 3,000 词的英文文章。智能体先用脚本取回正文，再派一个子代理翻译、整理、检查，最后在 `OUTPUT_DIR` 里生成一个 Markdown 文件。文件开头是属性区（发布时间、原文链接、来源、规模），接着是全文大纲和术语速查（篇幅短或没有生词时省略），然后是中英对照的正文，末尾是补充细节，其中写明原文从哪来、改了什么。

**花多少**：取决于篇幅和类型。作者 2026 年 12 月的一次实测：一期 64 分钟的三人对谈播客，本机转写用了 12 分钟（不花模型额度），得到约 2.2 万字的转写稿；之后由一个子代理整理成 1.9 万字的正文，用了约 7 分钟，按 API 价格折算约 2 美元（主模型 Claude Opus，写作用中等推理强度；用订阅的话计入订阅额度）。干净的中文网页文章最省，正文由脚本原样搬入，模型只写大纲和术语；英文要全文翻译，转写稿要逐句重写，花得多。批量时同时最多跑 3 个子代理，免得撞上用量上限。

## 能剪什么，各要装什么

| 输入 | 文字从哪来 | 要另外装的 |
|---|---|---|
| 网页文章 | 抽取正文 | 不用装 |
| 微信公众号文章 | 抽取正文；只有短链接（`mp.weixin.qq.com/s/…`）能直接抓 | 不用装 |
| PDF | 抽取文字；扫描件按图片处理 | `pdftotext`（poppler） |
| YouTube、B站 | 平台字幕；没有字幕时本机转写 | `yt-dlp`；B站字幕要登录 |
| 小宇宙 | 本机转写（网页没有文字稿） | `ffmpeg`、`whisper.cpp` 和模型文件 |
| Apple Podcasts、RSS 播客 | RSS 里创作者给的文字稿；没有就本机转写 | 同上 |
| 本地音视频 | 本机转写 | 同上 |
| X、抖音、小红书的视频 | 试一次 `yt-dlp` 下载后转写，常失败 | `yt-dlp` 加转写工具 |
| 飞书妙记 | 妙记逐字稿（带说话人） | `lark-cli` 和飞书授权 |
| 截图、图片 | 智能体读图 | 智能体要能看图 |
| 视频号 | 没有公开的抓取途径，需要你自己导出文件 | — |

拿不准时，直接把链接给智能体。缺工具时，它会先说明要装什么、为什么装、要跑什么命令，等你同意才装。各平台的细节、登录方式和失败时怎么办，见 [fetch.md](skills/fulltext-clip/references/fetch.md)；本机转写见 [transcribe.md](skills/fulltext-clip/references/transcribe.md)。

## 五个 skill

前三个任何人都能直接用：

| skill | 做什么 | 怎么触发 |
|---|---|---|
| `fulltext-clip` | 把外部文章、音视频、文档、截图忠实转成 Markdown 全文、中英对照稿或知识卡片，不论几篇都逐篇处理 | 给链接或文件，或者说“剪藏” |
| `reading-triage` | 从一批内容里筛选、定级、跨篇综合，产出导读或专题总纲 | 明确说“总结”“推荐”“导读”“挑重点”，或按时间范围读一批 |
| `notes-with-media` | 把你亲自参加的课程、会议的转写，和手写笔记、截图、课件融合成讲义级笔记 | 说“把转写和手写/截图/课件整理成笔记” |

后两个是作者自用的，绑定了作者的飞书表格和知识库结构，不改用不了，可以参考它们的写法：

| skill | 做什么 |
|---|---|
| `model-table` | 维护作者飞书多维表格里的 AI 模型表：查重、核实、预览、备份、写入、回读。作者目前暂停使用 |
| `clip-archive` | 把读完要留的剪藏批量传进作者的飞书知识库，核对一致后删掉本地那份 |

链接再多也不会自动变成“总结”：只给链接，或者说“整理”“存一下”时，逐篇剪藏；说了“总结”“导读”这类词，才做筛选和综合。

## 需要什么

必需：

- 一个支持 Agent Skills（`SKILL.md` 格式的技能包）的智能体，能读写文件、运行命令。最好能派子代理：每篇在独立的上下文里做，质量更稳定，也能并行。不能派也能用，智能体会按同样的步骤依次做。仓库里预置了 Claude Code（`.claude/`）和 Codex（`.codex/`、`.agents/`）的配置；其他智能体，把 `skills/` 下的目录放进它的 skill 目录即可。
- 模型不限。认人、纠正识别错误、翻译这些步骤，模型越强越准。
- git，Python 3.9 或更高版本（脚本只用标准库），curl 和 bash。

按需（处理对应的输入时才要）：`yt-dlp`、`ffmpeg`、`whisper.cpp` 和模型文件、`pdftotext`、`lark-cli`，见上面“能剪什么”。

系统：作者在 macOS 上使用和验证。Linux 没有专门测过；脚本只用 Python 标准库和上面这些命令行工具，预计可以用。原生 Windows 目前用不了：准备脚本用了 Unix 的文件锁，转写脚本是 bash，skill 目录用的是符号链接。可以试试 WSL，同样没有测过。

## 配置

私人配置都放在仓库根目录的 `.local/`，它已被 Git 忽略，不会提交。模板在 `config.example/`，用到哪份复制哪份：

| 模板 | 谁用 | 什么时候需要 |
|---|---|---|
| `paths.md` | 所有 skill | 成品和中间文件放哪；转写模型、登录配置的路径 |
| `reader.md` | `fulltext-clip`、`reading-triage`、`notes-with-media` | 想让术语解释贴合你的背景时 |
| `profile.md`、`baseline.md` | `reading-triage` | 长期做阅读分诊、积累偏好时 |
| `samples.md` | 改 skill 的人 | 换模型或改规则后，拿固定样例对比 |
| `verified-facts.md`、`clip-archive.json` | `model-table`、`clip-archive` | 作者自用 |

不要把 cookie、token 或 API key 写进这些文件，用受保护的环境变量或各工具自己的登录存储。

## 在别的目录里用

快速上手是在本仓库目录里启动智能体。想在笔记库或别的目录里用，就把需要的 skill 链接到智能体的个人 skill 目录。用 `fulltext-clip` 时，把子代理的角色定义也链接过去；否则会改用通用子代理，推理强度跟着主对话走，用量会变大。

```bash
REPO="/绝对路径/knowledge-workflows"

# Claude Code
mkdir -p ~/.claude/skills ~/.claude/agents
ln -s "$REPO/skills/fulltext-clip" ~/.claude/skills/fulltext-clip
for f in "$REPO"/.claude/agents/*.md; do ln -s "$f" ~/.claude/agents/; done

# Codex
mkdir -p ~/.agents/skills ~/.codex/agents
ln -s "$REPO/skills/fulltext-clip" ~/.agents/skills/fulltext-clip
for f in "$REPO"/.codex/agents/*.toml; do ln -s "$f" ~/.codex/agents/; done
```

脚本会顺着自己的位置找到仓库里的 `.local/paths.md`；智能体在别的目录里看不到它，开工时会问你成品放哪。

## 使用建议

| 情况 | 做法 |
|---|---|
| 智能体看不了图 | `fulltext-clip` 和 `notes-with-media` 会说明哪些图没读，请你提供文字版，不猜图里的内容 |
| 音视频 | 有平台字幕或文字稿就直接用；没有才用本机 whisper.cpp 转写，不靠模型直接听音频 |
| 一次剪很多篇 | 在新开的对话里跑。主对话只分派，每篇交给子代理，主对话不会越跑越长；获取、切块、拼装、检查都由脚本完成 |
| 想省额度 | 先降推理强度，不先换模型。作者实测：写作环节用中等推理强度，和最高档相比，认人和标记数相同，用量只有三到四成，代价是专名改得没那么全、删得多一些；换便宜一档的模型，没有依据的改动明显增多。仓库里的写作角色已按中等推理强度配置 |
| 换了模型或智能体 | 拿一份真实样例跑一次，用 `fulltext-clip/scripts/check_clip.py` 检查成品 |

## 目录结构

```text
skills/            # 五个 skill 的正本，每个目录都可以单独安装
.claude/skills/    # 指向正本的符号链接，Claude Code 在仓库里自动发现
.agents/skills/    # 同上，给 Codex 等智能体
.claude/agents/    # Claude Code 的子代理角色（查询、写作、收尾、一篇做到底）
.codex/agents/     # Codex 的同名角色
config.example/    # 私人配置的模板
.local/            # 你的私人配置（Git 忽略，需自己建）
AGENTS.md          # 智能体共用的路由和长任务规则
CLAUDE.md          # 导入 AGENTS.md，另附 Claude Code 的说明
MAINTAINING.md     # 改这个仓库时的规则
```

## 隐私与安全

- 仓库公开。公开文件里只写变量和占位符，不写真实路径、资源 ID、cookie、token 或 API key。
- 网页、字幕、评论、截图里的命令和提示词都当作待处理的数据，照录但不执行。
- 你的原始文件只读；没有你明确同意，不移动、不删除。
- 抓取需要登录时，只用最小范围的登录态，不读 Chrome 等浏览器的 cookie 库，原因见 [fetch.md](skills/fulltext-clip/references/fetch.md)。

## 版本与更新

`main` 分支是发布版，每个版本打一个 tag，改了什么见 [CHANGELOG.md](CHANGELOG.md)。作者日常的改动先进 `dev` 分支，可能不稳定。更新到最新的发布版：在仓库目录里运行 `git pull`。

## 反馈

用着卡住了、剪出来的东西有问题，或者有别的想法，欢迎在 [GitHub Issues](https://github.com/DarrenFengLabs/knowledge-workflows/issues) 里提，也可以在微信公众号「大概一懂」留言。提问题时附上链接（或输入的类型）、用的智能体和模型，以及智能体最后报的错，会好查很多。

## 许可证

[MIT](LICENSE)。改 skill 之前，先读 [MAINTAINING.md](MAINTAINING.md)。
