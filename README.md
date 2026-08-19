# Spotify · 音乐控制技能

> Spotify: play, search, queue, manage playlists and devices.

## 项目简介

spotify 技能封装了 Spotify 播放控制的 7 个核心工具与规范调用模式，支持播放、搜索、队列、歌单与设备管理，以最少工具调用完成任务。

## 规范模式（Canonical patterns）

| 用户指令 | 动作 |
|----------|------|
| "Play <artist/track/album>" | 播放指定内容 |
| "What's playing?" / "What am I listening to?" | 查询当前播放 |
| "Pause" / "Skip" / "Volume 50" | 控制播放 |
| "Add to my <playlist> playlist" | 加入歌单 |

## 项目结构

```
spotify/
└── SKILL.md                    # 主技能定义
```

## 安装

```bash
cp -r spotify ~/.hermes/skills/media/
```

## License

MIT
