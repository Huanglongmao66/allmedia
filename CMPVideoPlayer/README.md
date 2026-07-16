# CMPVideoPlayer

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0+-blue.svg)](https://kotlinlang.org/)
[![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-1.6+-green.svg)](https://www.jetbrains.com/lp/compose-multiplatform/)

一款基于 **Kotlin + Compose Multiplatform** 的跨平台视频播放软件，支持 Android、iOS、Windows、macOS。可播放本地视频与网络 MP4 / m3u8 / m3u 直播源，并支持播放进度记忆、收藏、倍速、全屏等功能。

## 功能特性

- 跨平台：Android / iOS / Windows / macOS
- 本地视频 + 在线视频双模式
- 播放器核心：播放/暂停、进度条、音量、倍速 0.5x - 3.0x、全屏、上一集/下一集
- 缓冲加载动画、错误重试页面
- 播放进度自动记忆与恢复
- 收藏与播放历史
- 自适应布局：手机竖屏、平板、桌面窗口
- 深色 / 浅色主题
- 扩展预留：音乐、图片、小说、漫画等媒体模块

## 技术栈

- **语言**：Kotlin
- **UI**：Compose Multiplatform
- **架构**：MVVM + ViewModel + Flow/StateFlow
- **存储**：DataStore Preferences
- **网络**：Ktor Client
- **播放器**：
  - Android：androidx.media3 (ExoPlayer)
  - Desktop：kmp-media / VLCJ
  - iOS：AVPlayer
- **依赖注入**：Koin（可选）
- **图片加载**：Coil 3

## 项目结构

```
CMPVideoPlayer/
├── composeApp/
│   ├── src/commonMain/kotlin/    # 跨平台公共代码
│   ├── src/androidMain/kotlin/   # Android 平台实现
│   ├── src/desktopMain/kotlin/   # Windows / macOS / Linux 实现
│   └── src/iosMain/kotlin/       # iOS 平台实现
├── iosApp/                       # iOS Xcode 工程 wrapper
├── docs/                         # 开发文档
└── gradle/                       # Gradle 配置
```

详细结构请参考 [docs/01-project-structure.md](docs/01-project-structure.md)。

## 文档索引

| 文档 | 说明 |
|------|------|
| [docs/01-project-structure.md](docs/01-project-structure.md) | 项目整体目录结构与模块职责 |
| [docs/02-development-task-plan.md](docs/02-development-task-plan.md) | 开发任务规划与里程碑 |
| [docs/03-development-process.md](docs/03-development-process.md) | 开发过程记录 |
| [docs/04-user-manual.md](docs/04-user-manual.md) | 软件使用说明 |
| [docs/05-layout-design.md](docs/05-layout-design.md) | 布局与扩展性设计 |

## 环境要求

- JDK 17+
- Android Studio Iguana+ 或 IntelliJ IDEA
- Android SDK 34+
- Xcode 15+（iOS 构建）
- Kotlin 2.0+
- Gradle 8.7+

## 依赖同步

```bash
./gradlew build
```

如需刷新依赖：

```bash
./gradlew --refresh-dependencies
```

## 各平台运行方式

### Android

```bash
# 连接真机或启动模拟器后
./gradlew :composeApp:installDebug
```

或在 Android Studio 中选择 `composeApp` 模块点击 Run。

### Desktop

```bash
./gradlew :composeApp:run
```

### iOS

1. 打开 `iosApp/iosApp.xcodeproj`。
2. 配置 Team 与 Bundle Identifier。
3. 选择模拟器或真机，点击 Run。

## 构建发布包

### Android APK / AAB

```bash
./gradlew :composeApp:assembleRelease
```

### Desktop 分发包

```bash
./gradlew :composeApp:package
```

### iOS

通过 Xcode 使用 Archive 导出 IPA。

## 核心模块说明

- `commonMain`：包含业务实体、ViewModel、Compose UI、通用工具、Repository 抽象。
- `androidMain`：Android 平台 actual 实现，包括 ExoPlayer、权限、文件选择器。
- `desktopMain`：桌面端 actual 实现，包括窗口管理、文件选择器、播放器桥接。
- `iosMain`：iOS 平台 actual 实现，包括 AVPlayer、ViewController。

## 扩展方向

项目为后续扩展预留了清晰的接口：

- 音乐：继承 `MediaEntity`，实现 `AudioPlayer`。
- 图片：实现 `ImageBrowser` 浏览组件。
- 小说/漫画：实现 `Reader` 阅读器组件，基于分页或滚动布局。

详见 [docs/05-layout-design.md](docs/05-layout-design.md)。

## 开源协议

[MIT License](LICENSE)

