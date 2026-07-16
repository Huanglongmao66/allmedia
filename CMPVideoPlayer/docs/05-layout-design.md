# CMPVideoPlayer 布局与扩展性设计文档

## 1. 设计目标

- 一套代码同时适配手机竖屏、平板横屏、桌面窗口缩放。
- 组件高度复用，业务逻辑与 UI 分离。
- 为音乐、图片、小说、漫画等媒体类型预留扩展入口。
- 支持深色 / 浅色主题切换。

## 2. 响应式布局策略

### 2.1 断点定义

```kotlin
enum class WindowWidthSizeClass {
    COMPACT,    // < 600dp，手机竖屏
    MEDIUM,     // 600dp - 840dp，小平板/手机横屏
    EXPANDED    // > 840dp，大平板/桌面
}

enum class WindowHeightSizeClass {
    COMPACT,    // < 480dp，手机横屏/桌面矮窗口
    MEDIUM,     // 480dp - 900dp
    EXPANDED    // > 900dp，手机竖屏/桌面高窗口
}
```

### 2.2 页面布局模式

| 页面 | COMPACT | MEDIUM | EXPANDED |
|------|---------|--------|----------|
| 首页 | 底部导航 + 2 列网格 | 侧边导航 + 3 列网格 | 侧边导航 + 4-6 列网格 |
| 播放页 | 播放器全宽 + 下方剧集列表 | 左侧播放器 + 右侧信息 | 左侧播放器 + 右侧信息 + 评论/弹幕区 |
| 本地扫描 | 单列列表 | 2 列网格 | 3 列网格 |
| 收藏历史 | Tab + 单列列表 | Tab + 2 列网格 | 双栏：收藏 + 历史 |

## 3. 页面布局详情

### 3.1 首页视频列表

```
┌─────────────────────────────────────┐
│  AppBar（标题 + 搜索 + 设置入口）    │
├─────────────────────────────────────┤
│                                     │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │
│  │Video│ │Video│ │Video│ │Video│  │
│  │Card │ │Card │ │Card │ │Card │  │
│  └─────┘ └─────┘ └─────┘ └─────┘  │
│                                     │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │
│  │Video│ │Video│ │Video│ │Video│  │
│  │Card │ │Card │ │Card │ │Card │  │
│  └─────┘ └─────┘ └─────┘ └─────┘  │
│                                     │
├─────────────────────────────────────┤
│  BottomNavigation（仅 COMPACT）     │
└─────────────────────────────────────┘
```

- `LazyVerticalGrid` 实现网格。
- `VideoCard` 组件复用。
- 导航在 COMPACT 使用底部栏，其他尺寸使用侧边导航 Rail。

### 3.2 播放详情页

#### 手机竖屏（COMPACT）

```
┌─────────────────────┐
│  全宽视频播放器      │
│  （16:9 或自适应）   │
├─────────────────────┤
│  标题 + 收藏按钮     │
├─────────────────────┤
│  简介 / 剧集列表     │
│  （可滚动）          │
└─────────────────────┘
```

#### 桌面/平板（EXPANDED / MEDIUM）

```
┌────────────────────────────┬───────────────┐
│                            │               │
│       视频播放器            │   视频信息    │
│                            │   + 收藏      │
│                            │               │
├────────────────────────────┤   剧集列表    │
│     播放器控制栏            │   （可滚动）   │
├────────────────────────────┴───────────────┤
│            相关推荐 / 评论预留区              │
└────────────────────────────────────────────┘
```

### 3.3 本地视频扫描页

```
┌─────────────────────────────────────┐
│  AppBar（标题 + 扫描按钮 + 选择目录）│
├─────────────────────────────────────┤
│  空状态 / 扫描中动画 / 视频列表      │
├─────────────────────────────────────┤
│  BottomNavigation（仅 COMPACT）     │
└─────────────────────────────────────┘
```

- 扫描中显示 `CircularProgressIndicator`。
- 无权限时显示引导按钮。

### 3.4 收藏历史页

```
┌─────────────────────────────────────┐
│  AppBar（标题）                      │
├─────────────────────────────────────┤
│  ┌──────────┬──────────┐            │
│  │  收藏    │  历史    │            │
│  └──────────┴──────────┘            │
├─────────────────────────────────────┤
│  列表内容                            │
├─────────────────────────────────────┤
│  BottomNavigation（仅 COMPACT）     │
└─────────────────────────────────────┘
```

- 使用 `TabRow` + `HorizontalPager`。
- 历史项显示上次播放进度。

## 4. 主题与颜色

### 4.1 颜色系统

```kotlin
object AppColors {
    val Primary = Color(0xFF1976D2)
    val PrimaryDark = Color(0xFF115293)
    val Accent = Color(0xFFFF4081)
    val BackgroundLight = Color(0xFFF5F5F5)
    val BackgroundDark = Color(0xFF121212)
    val SurfaceLight = Color(0xFFFFFFFF)
    val SurfaceDark = Color(0xFF1E1E1E)
    val OnPrimary = Color(0xFFFFFFFF)
    val Error = Color(0xFFB00020)
}
```

### 4.2 主题切换

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colors = if (darkTheme) DarkColorScheme else LightColorScheme
    MaterialTheme(
        colorScheme = colors,
        typography = AppTypography,
        content = content
    )
}
```

## 5. 组件复用设计

### 5.1 通用组件清单

| 组件 | 用途 | 参数 |
|------|------|------|
| `AdaptiveGrid` | 根据窗口宽度自动调整列数 | `columns`、`content`、`modifier` |
| `VideoCard` | 视频封面卡片 | `video`、`onClick`、`modifier` |
| `LoadingIndicator` | 缓冲/加载动画 | `message` |
| `ErrorRetry` | 错误重试页面 | `message`、`onRetry` |
| `EmptyState` | 空数据提示 | `icon`、`message`、`action` |
| `PlayerControllerOverlay` | 播放器控制器 | `state`、`onPlayPause`、`onSeek`、`onSpeed` 等 |
| `PlayerProgressSlider` | 可拖拽进度条 | `progress`、`buffered`、`duration`、`onSeek` |

### 5.2 组件层级

```
App.kt
├── AppTheme
│   └── NavHost / Scaffold
│       ├── HomeScreen
│       │   └── VideoCard (×N)
│       ├── PlayerScreen
│       │   └── VideoPlayer
│       │       ├── PlatformVideoSurface
│       │       └── PlayerControllerOverlay
│       ├── LocalScanScreen
│       └── FavoriteHistoryScreen
```

## 6. 扩展性设计

### 6.1 媒体类型抽象

```kotlin
sealed class MediaType(val name: String) {
    data object Video : MediaType("video")
    data object Audio : MediaType("audio")
    data object Image : MediaType("image")
    data object Novel : MediaType("novel")
    data object Comic : MediaType("comic")
}

abstract class MediaEntity(
    open val id: String,
    open val title: String,
    open val coverUrl: String?,
    open val mediaType: MediaType
)
```

### 6.2 播放器/浏览器抽象

```kotlin
interface MediaPlayer {
    fun prepare(source: MediaSource)
    fun play()
    fun pause()
    fun seekTo(position: Long)
    fun setSpeed(speed: Float)
    fun release()
    val state: StateFlow<PlaybackState>
}

interface MediaBrowser {
    @Composable
    fun Content(media: MediaEntity, modifier: Modifier)
}
```

### 6.3 导航扩展

```kotlin
sealed class Screen(val route: String) {
    data object Home : Screen("home")
    data object Player : Screen("player/{videoId}")
    data object Local : Screen("local")
    data object Favorite : Screen("favorite")
    
    // 扩展预留
    data object Music : Screen("music")
    data object Image : Screen("image")
    data object Novel : Screen("novel")
    data object Comic : Screen("comic")
}
```

新增媒体类型只需：

1. 创建对应的 `MediaEntity` 子类。
2. 实现 `MediaPlayer` 或 `MediaBrowser`。
3. 注册新的 `Screen` 路由与 ViewModel。
4. 在导航入口添加新标签。

### 6.4 数据存储扩展

DataStore 按 key 前缀隔离：

```kotlin
object DataStoreKeys {
    const val PROGRESS_PREFIX = "progress_"
    const val FAVORITE_PREFIX = "favorite_"
    const val SETTING_PREFIX = "setting_"
    const val HISTORY_PREFIX = "history_"
}
```

新增媒体类型的进度、收藏可直接复用 `AppDataStore`，只需更换 key 生成规则。

## 7. 无障碍与交互

- 所有可点击组件提供 `contentDescription`。
- 进度条支持键盘左右键微调。
- 桌面端支持快捷键：空格播放/暂停、F 全屏、Esc 退出全屏、方向键快进/快退。
- 移动端支持手势：左侧上下滑动调节亮度、右侧上下滑动调节音量、左右滑动快进/快退。

