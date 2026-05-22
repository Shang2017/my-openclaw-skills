# 我的 OpenClaw Skills 收藏夹

整理自 [clawhub.ai](https://clawhub.ai) 和本地 skills，备份/收藏用。

## 统计

- **总计：** 59 个 skills
- **来源：** `/app/skills/` (官方/社区) + `~/.openclaw/skills/` (个人)
- **追加安装：** `skill-git-scm`, `problem-to-action` (clawhub 拉取)

## Skills 索引

### 开发 / 工具

| Skill | 描述 |
|-------|------|
| `clawhub` | ClawHub CLI — 搜索/安装/发布 skills |
| `coding-agent` | 委托编码任务给 Codex、Claude Code 等 |
| `github` | GitHub 操作（issues、PR 等） |
| `gh-issues` | GitHub Issues 管理 |
| `skill-creator` | 创建/编辑/审核 AgentSkills |
| `node-connect` | OpenClaw 节点连接故障排查 |
| `session-logs` | 会话日志管理 |
| `skill-git-scm` | Clone 或更新 git 仓库到本地 |

### 效率 / 任务流

| Skill | 描述 |
|-------|------|
| `taskflow` | 跨 detached tasks 的 durable flow substrate |
| `taskflow-inbox-triage` | 收件箱分类 TaskFlow 模式示例 |
| `problem-to-action` | 8步问题→方案分析器 |
| `session-memory-writer` | 将会话结果写入 memory/YYYY-MM-DD.md |

### 消息 / 社交

| Skill | 描述 |
|-------|------|
| `discord` | Discord 操作 |
| `slack` | Slack 操作 |
| `imsg` | iMessage 操作 |
| `wacli` | WhatsApp 操作 |

### 生活 / 效率

| Skill | 描述 |
|-------|------|
| `weather` | 天气查询（wttr.in / Open-Meteo） |
| `wol-api` | 订餐 API |
| `gog` | 音乐搜索/播放 |
| `songsee` | 歌曲识别 |
| `spotify-player` | Spotify 控制 |
| `sonoscli` | Sonos 音箱控制 |
| `openhue` | Philips Hue 灯光控制 |
| `blucli` | 蓝牙控制 |
| `bluebubbles` | macOS 消息 |
| `bear-notes` | Bear Notes 操作 |
| `apple-notes` | Apple Notes 操作 |
| `apple-reminders` | Apple Reminders 操作 |
| `things-mac` | Things.app 操作 |
| `obsidian` | Obsidian vault 操作 |
| `notion` | Notion 操作 |
| `trello` | Trello 操作 |
| `summarize` | 内容摘要 |

### 媒体 / 视觉

| Skill | 描述 |
|-------|------|
| `video-frames` | 视频帧提取 |
| `video-create-ai-free` | AI 视频编辑 |
| `image` | 图像分析 |
| `camsnap` | 摄像头拍照 |
| `nano-pdf` | PDF 处理 |
| `canvas` | 白板操作 |
| `peekaboo` | macOS UI 自动化 |

### 语音 / 音频

| Skill | 描述 |
|-------|------|
| `sag` | ElevenLabs TTS 语音故事 |
| `voice-call` | 语音通话 |
| `openai-whisper` | Whisper 本地录音转文字 |
| `openai-whisper-api` | Whisper API 转文字 |
| `sherpa-onnx-tts` | Sherpa ONNX TTS |

### 企业微信插件

| Skill | 描述 |
|-------|------|
| `wecom-msg` | 企业微信消息 |
| `wecom-schedule` | 企业微信日程 |
| `wecom-meeting-create` | 创建会议 |
| `wecom-meeting-manage` | 会议管理 |
| `wecom-meeting-query` | 会议查询 |
| `wecom-get-todo-list` | 待办列表 |
| `wecom-get-todo-detail` | 待办详情 |
| `wecom-edit-todo` | 编辑待办 |
| `wecom-doc-manager` | 文档管理 |
| `wecom-smartsheet-schema` | 智能表格结构 |
| `wecom-smartsheet-data` | 智能表格数据 |
| `wecom-contact-lookup` | 通讯录查询 |
| `wecom-send-media` | 发送媒体文件 |
| `wecom-send-template-card` | 发送卡片消息 |
| `wecom-preflight` | 前置条件检查 |

### 个人技能（本地）

| Skill | 描述 |
|-------|------|
| `embedded-firmware` | 嵌入式固件开发（ESP32/PX4/ArduPilot/Betaflight） |
| `novel-writing` | 网络小说创作技巧 |
| `paperclip` | Paperclip 任务协作 |
| `wechat-official-account` | 微信公众号运营 |

### 系统 / 健康

| Skill | 描述 |
|-------|------|
| `healthcheck` | 主机安全加固和风险配置 |
| `himalaya` | 邮件客户端 |
| `ordercli` | 订单管理 |
| `oracle` | Oracle 数据库 |
| `mcporter` | Minecraft 服务器管理 |
| `xurl` | URL 处理 |
| `gifgrep` | GIF 搜索 |
| `model-usage` | 模型使用统计 |
| `gemini` | Google Gemini 操作 |
| `eightctl` | 物联网控制 |
| `goplaces` | 地点推荐 |

## 安装方式

```bash
# 用 clawhub 安装任意 skill
npm i -g clawhub
clawhub install <slug> --dir ./skills

# 或者直接把 skills 目录 clone 下来用
```

## 许可证

CC0 / 公开分享