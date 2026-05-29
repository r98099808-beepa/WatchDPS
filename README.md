# WatchDPS

一款为 **Wear OS** 智能手表打造的 **DeepSeek AI** 聊天客户端。

在你的手腕上直接对话 DeepSeek，无需掏出手机。
(前提是你的手表已经有了esim，没有也没关系能连wifi照样可以用)
(建议先学会如何使用wearos工具箱或其他adb调试工具在手表上安装apk文件，该项目落地需要将apk文件安装到手表上，不同手表安装方式不同也没有上架应用商店)

## 特点

- **⌚ 圆形屏幕适配** — UI 针对圆形裁切优化，单手可操作
- **💬 原生 AI 对话** — 流畅消息列表，支持输入发送
- **🔒 API Key 本地存储** — DataStore 安全保存，脱敏显示
- **📊 Token 用量追踪** — 实时统计累计消耗
- **🎨 暗色主题** — AMOLED 友好配色，低功耗

## 截图

| 主页 | 对话 | 用户设置 |
|------|------|---------|
| 两个按钮导航 | 消息列表 | API Key 管理 |

## 快速开始

### 前置要求

- Android Studio（Hedgehog 2023.1.1+）
- Wear OS 手表或模拟器，API 30+
- [DeepSeek API Key](https://platform.deepseek.com/api_keys)

### 构建安装

```bash
git clone https://github.com/yangzedian/watchdps.git
cd watchdps
./gradlew assembleDebug
```

推送到手表：

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 配置

1. 打开 WatchDPS → 点击 **用户**
2. 输入 DeepSeek API Key → **保存**
3. 返回主页点击 **对话** 开始使用

## 技术栈

| 层 | 技术 |
|---|---|
| 语言 | Kotlin 1.9.22 |
| UI | Jetpack Compose for Wear OS |
| 网络 | Retrofit 2 + OkHttp 4 |
| 存储 | DataStore Preferences |
| 架构 | ViewModel + StateFlow |
| 最低 SDK | 30 (Android 11) |
| 目标 SDK | 34 |

## 项目结构

```
watchdps/
├── app/
│   └── src/main/java/com/yangzedian/watchdps/
│       ├── MainActivity.kt          # 主 Activity + 导航
│       ├── data/PreferencesManager.kt # 持久化
│       ├── model/ChatMessage.kt     # 数据模型
│       ├── network/                 # DeepSeek API
│       ├── ui/                      # Compose 界面
│       └── viewmodel/               # 业务逻辑
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/
```

## License

MIT
