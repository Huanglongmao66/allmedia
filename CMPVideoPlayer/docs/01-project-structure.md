# CMPVideoPlayer 项目整体结构

> 项目名：`CMPVideoPlayer`  
> 技术栈：Kotlin + Compose Multiplatform + MVVM + DataStore + kmp-media / media3  
> 目标平台：Android / iOS / Windows / macOS  

## 1. 目录层级

```
CMPVideoPlayer/
├── README.md                          # 项目总览与快速启动
├── docs/                              # 开发文档
│   ├── 01-project-structure.md        # 本文档：项目结构
│   ├── 02-development-task-plan.md    # 开发任务规划
│   ├── 03-development-process.md      # 开发过程记录（随开发更新）
│   ├── 04-user-manual.md              # 软件使用说明
│   └── 05-layout-design.md            # 布局与扩展性设计
├── gradle/
│   ├── libs.versions.toml             # 版本集中管理
│   └── wrapper/
├── build.gradle.kts                   # 根项目构建脚本
├── settings.gradle.kts                # 项目设置
├── gradle.properties                  # Gradle 属性
├── composeApp/                        # Compose Multiplatform 主模块
│   ├── build.gradle.kts               # common/android/desktop/ios 配置
│   └── src/
│       ├── commonMain/                # 公共共享代码（业务核心 + UI）
│       │   ├── kotlin/
│       │   │   └── com/cmp/video/
│       │   │       ├── App.kt                     # 应用根入口
│       │   │       ├── di/
│       │   │       │   └── AppModule.kt           # Koin / 手动依赖注入
│       │   │       ├── data/
│       │   │       │   ├── local/
│       │   │       │   │   ├── AppDataStore.kt    # DataStore 封装
│       │   │       │   │   ├── VideoProgressDao.kt # 播放进度存取
│       │   │       │   │   └── FavoriteDao.kt     # 收藏存取
│       │   │       │   ├── model/
│       │   │       │   │   ├── VideoEntity.kt     # 视频实体
│       │   │       │   │   ├── PlaybackState.kt   # 播放状态
│       │   │       │   │   └── PlayMode.kt        # 播放模式枚举
│       │   │       │   └── repository/
│       │   │       │       ├── VideoRepository.kt
│       │   │       │       └── LocalVideoScanner.kt
│       │   │       ├── domain/
│       │   │       │   ├── usecase/
│       │   │       │   │   ├── GetVideoListUseCase.kt
│       │   │       │   │   ├── SaveProgressUseCase.kt
│       │   │       │   │   └── ToggleFavoriteUseCase.kt
│       │   │       │   └── util/
│       │   │       │       ├── TimeFormatter.kt   # 时间格式化
│       │   │       │       ├── FileParser.kt      # 文件/M3U解析
│       │   │       │       └── HttpClient.kt      # 简易网络请求封装
│       │   │       ├── ui/
│       │   │       │   ├── theme/
│       │   │       │   │   ├── Color.kt
│       │   │       │   │   ├── Theme.kt
│       │   │       │   │   └── Type.kt
│       │   │       │   ├── components/
│       │   │       │   │   ├── AdaptiveGrid.kt
│       │   │       │   │   ├── VideoCard.kt
│       │   │       │   │   ├── LoadingIndicator.kt
│       │   │       │   │   └── ErrorRetry.kt
│       │   │       │   ├── player/
│       │   │       │   │   ├── VideoPlayer.kt            # 播放器容器
│       │   │       │   │   ├── PlayerControllerOverlay.kt # 控制器 UI
│       │   │       │   │   ├── PlayerProgressSlider.kt
│       │   │       │   │   ├── VolumeBrightnessSlider.kt
│       │   │       │   │   └── PlaybackSpeedMenu.kt
│       │   │       │   ├── screens/
│       │   │       │   │   ├── HomeScreen.kt
│       │   │       │   │   ├── PlayerScreen.kt
│       │   │       │   │   ├── LocalScanScreen.kt
│       │   │       │   │   └── FavoriteHistoryScreen.kt
│       │   │       │   └── viewmodel/
│       │   │       │       ├── HomeViewModel.kt
│       │   │       │       └── PlayerViewModel.kt
│       │   └── resources/
│       │       ├── compose-multiplatform.xml
│       │       └── drawable/
│       ├── androidMain/               # Android 平台专属
│       │   ├── kotlin/com/cmp/video/
│       │   │   ├── MainActivity.kt
│       │   │   ├── platform/
│       │   │   │   ├── VideoPlayer.android.kt      # expect/actual 播放器桥接
│       │   │   │   ├── PermissionManager.android.kt
│       │   │   │   └── FilePicker.android.kt
│       │   │   └── di/
│       │   │       └── AndroidModule.kt
│       │   └── AndroidManifest.xml
│       ├── desktopMain/               # Windows / macOS / Linux (JVM)
│       │   ├── kotlin/com/cmp/video/
│       │   │   ├── main.kt
│       │   │   └── platform/
│       │   │       ├── VideoPlayer.desktop.kt
│       │   │       ├── PermissionManager.desktop.kt
│       │   │       └── FilePicker.desktop.kt
│       │   └── resources/
│       └── iosMain/                   # iOS 平台专属
│           ├── kotlin/com/cmp/video/
│           │   ├── MainViewController.kt
│           │   └── platform/
│           │       ├── VideoPlayer.ios.kt
│           │       ├── PermissionManager.ios.kt
│           │       └── FilePicker.ios.kt
├── androidApp/                        # 可选：Android 独立入口模块（本项目不拆分）
├── desktopApp/                        # 可选：Desktop 独立入口模块（本项目不拆分）
└── iosApp/                            # iOS Xcode 工程 wrapper
    ├── iosApp.xcodeproj
    └── iosApp/ContentView.swift

```

## 2. 模块职责说明

| 模块 | 职责 |
|------|------|
| `commonMain` | 跨平台共享：实体、状态、Repository、UseCase、ViewModel、Compose UI、通用工具 |
| `androidMain` | Android 平台 actual 实现：Activity、权限申请、Media3 桥接、文件选择器 |
| `desktopMain` | 桌面端 actual 实现：main 函数、文件选择器、VLC/MediaPlayer 桥接、kmp-media 桌面适配 |
| `iosMain` | iOS actual 实现：ViewController、AVPlayer 桥接、权限处理 |

## 3. 分层架构

```
┌─────────────────────────────────────────────┐
│  UI Layer (Compose / Screens / Components)   │
├─────────────────────────────────────────────┤
│  State Holder (ViewModel + StateFlow)        │
├─────────────────────────────────────────────┤
│  Domain Layer (UseCase)                      │
├─────────────────────────────────────────────┤
│  Data Layer (Repository + DataStore + API)   │
├─────────────────────────────────────────────┤
│  Platform Layer (expect/actual)              │
└─────────────────────────────────────────────┘
```

## 4. 扩展性预留

为支持后续扩展音乐、图片、小说、漫画，项目采用以下设计：

- **通用媒体实体基类**：`MediaEntity` 作为抽象基类，`VideoEntity`、`AudioEntity`、`ImageEntity`、`NovelEntity`、`ComicEntity` 继承或组合。
- **数据源抽象**：`MediaRepository<T>` 泛型接口，不同媒体类型实现不同 Repository。
- **播放/浏览引擎抽象**：`MediaPlayer`、`MediaBrowser` 接口，视频、音频、图片浏览分别实现。
- **导航入口扩展**：首页底部导航或侧边栏预留 `MediaType` 枚举，新增类型只需注册路由与 ViewModel。
- **DataStore 统一存储**：所有播放进度、收藏、设置使用统一的 `AppDataStore` 按 key 前缀隔离。

