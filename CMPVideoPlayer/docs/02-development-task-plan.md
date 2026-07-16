# CMPVideoPlayer 开发任务规划

## 1. 项目目标

开发一款基于 Kotlin + Compose Multiplatform 的跨平台视频播放软件，支持：

- 平台：Android、iOS、Windows、macOS
- 视频源：本地视频文件、网络 MP4、网络 m3u8 / m3u 直播源
- 核心能力：播放控制、进度记忆、收藏、倍速、音量、全屏、上一集/下一集
- 架构：MVVM + StateFlow + DataStore
- 扩展预留：音乐、图片、小说、漫画等媒体模块

## 2. 里程碑划分

### Milestone 1：工程搭建与依赖配置（1 轮迭代）

| 任务 | 说明 | 优先级 |
|------|------|--------|
| 创建 CMP 工程骨架 | 使用 Kotlin Multiplatform Wizard 或手动创建 `composeApp` 模块 | 高 |
| 配置 Gradle 版本目录 | `libs.versions.toml` 管理 CMP、Compose、ViewModel、DataStore、Ktor、Koin、媒体库版本 | 高 |
| 根项目 build.gradle.kts | 配置 plugins、依赖仓库、编译选项 | 高 |
| composeApp build.gradle.kts | 配置 `commonMain`、`androidMain`、`desktopMain`、`iosMain` source sets 与依赖 | 高 |
| AndroidManifest 与权限 | 网络、存储、画中画等权限 | 高 |
| iOS 工程 wrapper | 配置 `iosApp` Xcode 工程与 `MainViewController` | 中 |
| Desktop 入口 | 配置 `desktopMain` main 函数与窗口 | 中 |

### Milestone 2：公共层基础（1 轮迭代）

| 任务 | 说明 | 优先级 |
|------|------|--------|
| 媒体实体基类设计 | `MediaEntity`、`VideoEntity`、`PlayMode` | 高 |
| 播放状态数据类 | `PlaybackState`：播放/暂停/缓冲/进度/倍速/音量/错误 | 高 |
| DataStore 封装 | `AppDataStore` 统一存储进度、收藏、设置 | 高 |
| 通用工具类 | `TimeFormatter`、`FileParser`、`HttpClient` | 高 |
| Repository 层 | `VideoRepository`、`LocalVideoScanner`、`FavoriteRepository` | 高 |
| UseCase 层 | 视频列表、保存进度、切换收藏 | 中 |

### Milestone 3：播放器核心（2 轮迭代）

| 任务 | 说明 | 优先级 |
|------|------|--------|
| 播放器平台抽象 | `expect` 定义 `VideoPlayer`、`PlayerController` | 高 |
| Android 播放器实现 | media3 ExoPlayer 桥接 | 高 |
| Desktop 播放器实现 | kmp-media / VLCJ / JavaFX 播放器桥接 | 高 |
| iOS 播放器实现 | AVPlayer 桥接 | 中 |
| 播放器状态同步 | 将平台播放器事件映射到 `PlaybackState` | 高 |
| 缓冲与错误处理 | 缓冲动画、错误重试、网络失效提示 | 高 |
| 播放器 Compose 容器 | `VideoPlayer` 组件 + `PlayerControllerOverlay` | 高 |
| 自定义控制器 UI | 播放/暂停、进度条、倍速、音量、全屏、上一集/下一集 | 高 |

### Milestone 4：页面 UI 开发（2 轮迭代）

| 任务 | 说明 | 优先级 |
|------|------|--------|
| 主题与颜色 | 暗黑/亮色模式、Typography、Color Scheme | 高 |
| 通用组件 | `VideoCard`、`AdaptiveGrid`、`LoadingIndicator`、`ErrorRetry` | 高 |
| 首页视频列表 | 网格布局、封面+标题、点击跳转 | 高 |
| 播放详情页 | 播放器 + 剧集列表 + 收藏按钮 | 高 |
| 本地视频扫描页 | 扫描本地目录、展示本地视频 | 高 |
| 收藏历史页 | 收藏列表、播放历史 | 中 |
| 自适应布局 | 手机竖屏、平板、桌面窗口多尺寸适配 | 高 |

### Milestone 5：权限与平台适配（1 轮迭代）

| 任务 | 说明 | 优先级 |
|------|------|--------|
| Android 权限 | 存储/网络权限申请封装、Android 13+ 权限适配 | 高 |
| Desktop 文件选择器 | JFileChooser / Compose Dialog 封装 | 高 |
| iOS 权限 | 相册/文件访问说明 | 中 |
| 全屏适配 | 各平台全屏/退出全屏实现 | 中 |

### Milestone 6：扩展与优化（1 轮迭代）

| 任务 | 说明 | 优先级 |
|------|------|--------|
| 倍速 0.5x - 3.0x | 播放速度调节 | 高 |
| 记住播放位置 | 退出/切换视频自动恢复进度 | 高 |
| m3u8 / m3u 直播源 | 支持 HLS 与直播源解析 | 高 |
| CMS 源扩展接口 | 为后续 CMS 接口预留解析框架 | 中 |
| 弹幕预留 | 弹幕数据结构与渲染层接口 | 低 |
| 播放列表 | 上一集/下一集逻辑 | 中 |
| 后台播放 | Android 前台服务 / iOS 后台音频 | 低 |
| 硬件解码适配 | 平台侧启用硬件解码开关 | 中 |
| 暗黑模式 | 主题切换与跟随系统 | 中 |

### Milestone 7：文档更新与交付（1 轮迭代）

| 任务 | 说明 | 优先级 |
|------|------|--------|
| 更新开发过程文档 | 记录实现细节、遇到的问题、解决方案 | 高 |
| 更新 README | 运行说明、平台启动、依赖同步 | 高 |
| 编写使用说明 | 面向最终用户的操作手册 | 高 |
| 编写布局文档 | 页面布局说明与扩展设计 | 中 |
| 代码审核 | Kotlin 规范、注释、异常处理、架构审查 | 高 |

## 3. 任务优先级总览

```
高：工程骨架、Gradle 配置、公共层、播放器桥接、页面核心、权限、进度记忆
中：iOS 播放器、收藏历史、CMS 预留、硬件解码、暗黑模式
低：弹幕、后台播放、小说/漫画扩展（仅预留接口）
```

## 4. 风险与应对

| 风险 | 应对 |
|------|------|
| iOS 真机调试环境缺失 | 优先保证 Android + Desktop 可用，iOS 代码保持平台抽象 |
| Desktop 端视频解码能力弱 | 采用 kmp-media + VLCJ 双方案兜底 |
| m3u8 直播源解析失败 | 统一错误回调 + 重试机制 |
| DataStore 性能瓶颈 | 播放进度批量保存，避免逐秒写入 |
| 跨平台 UI 尺寸差异 | 使用 `WindowSizeClass` + 自定义断点适配 |

## 5. 代码规范

- 全部使用 Kotlin，禁止 Java 混写。
- 命名遵循 Kotlin 规范：类名大驼峰、函数/变量小驼峰、常量全大写下划线。
- 所有 public 类、函数、复杂逻辑必须添加中文或英文注释。
- ViewModel 不直接持有平台依赖，通过 Repository / UseCase 解耦。
- 异常处理集中在 Repository 与平台层，UI 只消费 `Result<T>` 或 `UiState`。
- Compose 状态使用 `remember`、`derivedStateOf`、`collectAsStateWithLifecycle`。

