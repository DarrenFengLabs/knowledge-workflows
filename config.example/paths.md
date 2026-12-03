# 路径与私有资源 ID 模板

> 克隆后复制为 `.local/paths.md`，只在那份里填真实值。`.local/` 已被 Git 忽略。路径写绝对路径，含空格也没关系。没填的项保持 `<…>` 原样，会被当作没配置。

## 目录

前两项必填；不填的话，智能体开工时会问你。其余几项用到时再填。

| 变量 | 值 |
|---|---|
| `OUTPUT_DIR` | `<必填：成品 Markdown 放在哪，如 Obsidian 库里放剪藏的文件夹>` |
| `STAGING_DIR` | `<必填：中间文件放在哪，如下载的原文、音频、分块、工作单>` |
| `WHISPER_MODEL` | `<按需：whisper.cpp 模型文件，本机转写没有字幕的音视频时用>` |
| `FIREFOX_YTDLP_PROFILE` | `<按需：Firefox 专用配置 ytdlp 的目录完整路径，B站字幕等需要登录时用>` |
| `YTDLP_COOKIES_FILE` | `<按需：X 等单站导出的 cookies.txt 的私有位置，权限 600>` |

`STAGING_DIR` 里会有大型媒体和很多中间文件，建议选一个不被云盘同步、也不在笔记库里的目录。

## 模型表（仅 model-table 需要，作者自用）

| 项 | 值 |
|---|---|
| Base token | `<base_token>` |
| AI 模型表 | `<table_id>` |
| AI 工具表 | `<table_id>` |
| 模型评测表 | `<table_id>` |
| 相关视图 | `<view_id>` |
| 相关字段 | `<field_id>` |

不要在这里保存 API key、用户 access token 或 cookie；使用受保护的环境变量或客户端认证存储。
