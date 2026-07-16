# CMPVideoPlayer 开发过程文档

> 本文档记录 CMPVideoPlayer 从立项到交付的全过程。每次开发迭代后应更新本节。

## 1. 开发阶段记录

### 阶段 0：需求梳理与文档先行

- **日期**：2026-07-16
- **目标**：明确技术栈、平台范围、核心功能、扩展方向，输出完整规划文档。
- **产出**：
  - [01-project-structure.md](01-project-structure.md)
  - [02-development-task-plan.md](02-development-task-plan.md)
  - [03-development-process.md](03-development-process.md)（本文档）
  - [04-user-manual.md](04-user-manual.md)
  - [05-layout-design.md](05-layout-design.md)
  - [README.md](../README.md)
- **关键决策**：
  - 采用单模块 `composeApp` 结构，减少跨模块维护成本。
  - 使用 `expect/actual` 机制隔离平台播放器实现。
  - DataStore 统一负责进度、收藏、播放设置持久化。
  - 为音乐、图片、小说、漫画预留通用媒体抽象。

### 阶段 1：工程搭建（待开发）

- **目标**：创建 CMP 工程并配置 Gradle。
- **预计内容**：
  - 生成 `composeApp` 模块与 `iosApp` wrapper。
  - 配置 `libs.versions.toml` 版本目录。
  - 完成根目录、common、android、desktop 的 `build.gradle.kts`。
  - 配置 AndroidManifest、iOS Info.plist、Desktop main 入口。
- **验收标准**：`./gradlew build` 在 common / android / desktop 三个目标上通过。

### 阶段 2：公共层实现（待开发）

- **目标**：完成跨平台共享的业务实体、状态、工具、Repository。
- **预计内容**：
  - `MediaEntity`、`VideoEntity`、`PlaybackState`、`PlayMode`
  - `AppDataStore`、`VideoProgressDao`、`FavoriteDao`
  - `TimeFormatter`、`FileParser`、`HttpClient`
  - `VideoRepository`、`LocalVideoScanner`、UseCase
- **验收标准**：commonMain 模块可独立编译，单元测试通过。

### 阶段 3：播放器平台实现（待开发）

- **目标**：实现 Android / Desktop / iOS 三端播放器桥接。
- **预计内容**：
  - `expect class PlayerController`
  - Android：ExoPlayer 封装
  - Desktop：kmp-media / VLCJ 封装
  - iOS：AVPlayer 封装
  - 缓冲、错误、进度、倍速、音量事件统一回调
- **验收标准**：三端均可播放本地 MP4 与网络 MP4。

### 阶段 4：UI 页面实现（待开发）

- **目标**：完成首页、播放页、本地扫描页、收藏历史页。
- **预计内容**：
  - 主题、通用组件、ViewModel
  - HomeScreen、PlayerScreen、LocalScanScreen、FavoriteHistoryScreen
  - 自适应布局与暗黑模式
- **验收标准**：Android 真机与 Desktop 窗口均可正常浏览与播放。

### 阶段 5：权限与平台适配（待开发）

- **目标**：处理 Android 存储/网络权限、Desktop 文件选择器。
- **预计内容**：
  - `PermissionManager` 封装
  - `FilePicker` 封装
  - 全屏切换实现
- **验收标准**：本地视频可正常扫描，无权限崩溃。

### 阶段 6：扩展与优化（待开发）

- **目标**：实现倍速、进度记忆、m3u8/m3u 直播源、CMS 接口预留。
- **预计内容**：
  - 倍速菜单 0.5x - 3.0x
  - 自动保存与恢复播放位置
  - m3u 文件解析
  - 弹幕/播放列表/后台播放/硬件解码接口预留
- **验收标准**：m3u8 可播放，进度恢复误差 < 3 秒。

### 阶段 7：文档更新与交付（待开发）

- **目标**：更新 README、使用说明、布局文档，完成代码审核。
- **预计内容**：
  - 补充运行说明与截图
  - 更新开发过程记录
  - 代码规范检查
- **验收标准**：文档与代码一致，可交付。

## 2. 技术决策记录

| 决策项 | 方案 | 理由 |
|--------|------|------|
| 架构模式 | MVVM + StateFlow | Compose 官方推荐，状态管理清晰 |
| 依赖注入 | Koin（推荐）或手动注入 | Koin 支持 CMP，配置简单 |
| 网络请求 | Ktor Client | 跨平台，支持协程 |
| 视频播放 | Android=media3，Desktop=kmp-media，iOS=AVPlayer | 各平台原生能力最强 |
| 本地存储 | DataStore Preferences | 跨平台（androidx.datastore 通过 CMP 支持） |
| 导航 | Voyager 或 Compose Navigation | 根据版本兼容性选择 |
| 图片加载 | Coil 3（跨平台） | 支持 Compose Multiplatform |

## 3. 问题与解决方案

> 开发过程中遇到的问题记录在此处。

| 问题 | 原因 | 解决方案 | 状态 |
|------|------|----------|------|
| 待填充 | - | - | - |

## 4. 后续优化方向

- 接入 CMS 源解析（JSON/XML）
- 弹幕渲染引擎
- 后台播放与音频焦点管理
- 投屏（DLNA/AirPlay）
- 音乐、图片、小说、漫画模块独立成子模块

