# dingtalk-linux-notifier

钉钉 Linux 版消息提醒增强工具。

在 GNOME Wayland 桌面环境下，钉钉的托盘图标闪烁不明显，@提及消息更是完全没有提醒。本工具通过监控 D-Bus 托盘图标信号和钉钉本地日志，实现可靠的新消息和 @提及通知。

## 功能

- **托盘图标闪烁检测** — 监控 D-Bus `NewIcon` 信号，检测图标快速闪烁（新消息标志）
- **@提及检测** — 监控钉钉日志中的 `at_me_unread_count` 字段，精准识别有人 @你
- **声音提醒** — 播放系统提示音
- **桌面通知** — 弹出可点击的桌面通知，点击直接打开钉钉
- **自动激活窗口** — 收到消息时自动将钉钉窗口调到前台
- **防重复提醒** — 闪烁会话去重 + @提及 10 秒冷却

## 依赖

```
wmctrl xdotool paplay python3-gi (Notify)
```

Ubuntu/Debian 安装：

```bash
sudo apt install wmctrl xdotool pulseaudio-utils python3-gi
```

## 安装

```bash
# 1. 克隆仓库
git clone https://github.com/Vampx/dingtalk-linux-notifier.git
cd dingtalk-linux-notifier

# 2. 复制脚本到 PATH 目录
cp dingtalk-focus dingtalk-open dingtalk-notify ~/bin/
chmod +x ~/bin/dingtalk-focus ~/bin/dingtalk-open ~/bin/dingtalk-notify

# 3. 安装 systemd 用户服务
cp dingtalk-focus.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now dingtalk-focus.service
```

## 文件说明

| 文件 | 说明 |
|------|------|
| `dingtalk-focus` | 主服务，双线程监控托盘图标闪烁 + 日志 @提及 |
| `dingtalk-open` | 激活钉钉主窗口（wmctrl → gtk-launch 回退） |
| `dingtalk-notify` | 弹出可点击的桌面通知（libnotify GI 绑定） |
| `dingtalk-focus.service` | systemd 用户服务单元文件 |

## 工作原理

```
┌─────────────────────────────────────────────┐
│              dingtalk-focus                  │
│                                             │
│  Thread 1: D-Bus Monitor                    │
│  ┌───────────────────────────────┐          │
│  │ dbus-monitor → NewIcon 信号    │          │
│  │ 间隔 < 2s = 闪烁 → 提醒       │          │
│  └───────────────────────────────┘          │
│                                             │
│  Thread 2: Log Monitor                      │
│  ┌───────────────────────────────┐          │
│  │ tail -F 日志文件               │          │
│  │ at_me_unread_count > 0 → 提醒 │          │
│  └───────────────────────────────┘          │
│                                             │
│  提醒动作:                                   │
│  paplay → dingtalk-notify → dingtalk-open   │
└─────────────────────────────────────────────┘
```

### 托盘图标闪烁检测

钉钉收到新消息时，托盘图标会通过 D-Bus `StatusNotifierItem.NewIcon` 信号快速切换图标。脚本监控这个信号，当两次信号间隔小于 2 秒时判定为闪烁，触发一次提醒。

### @提及检测

钉钉在处理消息时会在日志中记录 `at_me_unread_count` 字段。当该值 > 0 时，表示有 @我的未读消息。脚本通过 `tail -F` 实时追踪当日日志文件，检测到此字段变化即触发提醒。

日志路径：`~/.config/DingTalk/log/dingtalk_YYYY_MM_DD.log`

## 查看状态

```bash
systemctl --user status dingtalk-focus.service

# 查看日志输出
journalctl --user -u dingtalk-focus.service -f
```

## 卸载

```bash
systemctl --user disable --now dingtalk-focus.service
rm ~/.config/systemd/user/dingtalk-focus.service
rm ~/bin/dingtalk-focus ~/bin/dingtalk-open ~/bin/dingtalk-notify
systemctl --user daemon-reload
```

## License

MIT
