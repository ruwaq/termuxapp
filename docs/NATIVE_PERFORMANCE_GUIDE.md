# Android Native Performance Guide
## Terminal Emulator — Production-Grade Performance

> Research compiled: March 2026
> Target: App that feels as smooth as a first-party Google/Samsung app

---

## Table of Contents

1. [App Startup Optimization](#1-app-startup-optimization)
2. [Jetpack Compose Performance](#2-jetpack-compose-performance)
3. [Memory Optimization](#3-memory-optimization)
4. [Battery Optimization](#4-battery-optimization)
5. [Rendering Performance](#5-rendering-performance)
6. [Process and Thread Management](#6-process-and-thread-management)
7. [Testing Performance](#7-testing-performance)
8. [Real-World Performance Targets](#8-real-world-performance-targets)

---

## 1. App Startup Optimization

### 1.1 Cold Start Time Targets

| Metric | Target | Description |
|--------|--------|-------------|
| TTID (Time to Initial Display) | < 500ms | First frame visible |
| TTFD (Time to Full Display) | < 1000ms | Terminal fully interactive |
| P95 cold start | < 800ms | 95th percentile across devices |

Cold start = app not in memory. The system creates the process, calls `Application.onCreate()`, creates the Activity, inflates layout, and draws the first frame.

### 1.2 Splash Screen API (Android 12+)

Use the system splash screen, never a custom SplashActivity:

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.core:core-splashscreen:1.0.1")
}
```

```xml
<!-- themes.xml -->
<style name="Theme.App.Splash" parent="Theme.SplashScreen">
    <item name="windowSplashScreenBackground">@color/surface</item>
    <item name="windowSplashScreenAnimatedIcon">@drawable/ic_terminal</item>
    <item name="postSplashScreenTheme">@style/Theme.App</item>
</style>
```

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        val splashScreen = installSplashScreen() // BEFORE super.onCreate()
        super.onCreate(savedInstanceState)

        // Keep splash while loading critical data
        splashScreen.setKeepOnScreenCondition {
            viewModel.isLoading.value
        }
    }
}
```

**Key rules:**
- Call `installSplashScreen()` BEFORE `super.onCreate()`
- Never use `Handler.postDelayed()` or `Thread.sleep()` to hold the splash
- Remove any legacy SplashActivity entirely (avoids double splash)

### 1.3 Baseline Profiles

Baseline Profiles pre-compile critical code paths via AOT, providing **~30% faster execution from first launch**. Meta saw **3-40% improvements** across Facebook and Instagram.

#### How ART Uses Baseline Profiles

1. Developer generates `baseline-prof.txt` with critical method rules
2. AGP compiles it to binary `baseline.prof` and packages in APK/AAB
3. At install time, ART AOT-compiles those methods
4. First launch runs pre-compiled code instead of interpreting/JIT-compiling

#### Generation Workflow

**Step 1: Add the Baseline Profile module**

```kotlin
// settings.gradle.kts
include(":baselineprofile")
```

```kotlin
// baselineprofile/build.gradle.kts
plugins {
    id("com.android.test")
    id("androidx.baselineprofile")
}

android {
    namespace = "com.app.baselineprofile"
    targetProjectPath = ":app"
}

baselineProfile {
    useConnectedDevices = true
}

dependencies {
    implementation("androidx.test.ext:junit:1.2.1")
    implementation("androidx.test.uiautomator:uiautomator:2.3.0")
    implementation("androidx.benchmark:benchmark-macro-junit4:1.3.3")
}
```

**Step 2: Write the profile generator**

```kotlin
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {
    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generateProfile() {
        rule.collect(packageName = "com.app.terminal") {
            // Cold start
            pressHome()
            startActivityAndWait()

            // Simulate critical user journeys
            // Open terminal tab
            device.findObject(By.res("terminal_input")).click()

            // Scroll terminal output
            device.findObject(By.res("terminal_output")).also {
                it.fling(Direction.DOWN)
                it.fling(Direction.UP)
            }

            // Switch tabs
            device.findObject(By.res("tab_bar")).swipe(Direction.LEFT, 0.5f)
        }
    }
}
```

**Step 3: Generate and apply**

```bash
./gradlew :app:generateBaselineProfile
```

The generated `baseline-prof.txt` goes to `app/src/main/baselineProfiles/`.

**Step 4: Configure the app module**

```kotlin
// app/build.gradle.kts
plugins {
    id("androidx.baselineprofile")
}

dependencies {
    implementation("androidx.profileinstaller:profileinstaller:1.4.1")
    baselineProfile(project(":baselineprofile"))
}

baselineProfile {
    automaticGenerationDuringBuild = true
    saveInSrc = true
}
```

#### Baseline Profiles vs Cloud Profiles

| Aspect | Baseline Profiles | Cloud Profiles |
|--------|-------------------|----------------|
| Source | Developer-defined | Google Play aggregated |
| Available | Immediately at install | Hours to days after update |
| Coverage | API 24+ (with profileinstaller) | API 28+ only |
| Control | Full developer control | Automatic |

**Use both**: Baseline Profiles provide immediate optimization; Cloud Profiles fine-tune over time.

#### Startup Profiles (Additional ~15%)

Startup Profiles optimize DEX layout for startup:

```kotlin
@Test
fun generateStartupProfile() {
    rule.collect(
        packageName = "com.app.terminal",
        includeInStartupProfile = true // Only startup code
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

### 1.4 Measuring Startup Time Accurately

**With Macrobenchmark:**

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule
    val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = benchmarkRule.measureRepeated(
        packageName = "com.app.terminal",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

Outputs `timeToInitialDisplayMs` (TTID) and `timeToFullDisplayMs` (TTFD). Focus on **median** values.

**Signal TTFD manually:**

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            TerminalApp(onReady = {
                reportFullyDrawn() // Signal TTFD
            })
        }
    }
}
```

**With ADB:**

```bash
adb shell am start-activity -W -n com.app.terminal/.MainActivity
# Reports: TotalTime (TTID)
```

**With Logcat:**

```bash
adb logcat | grep "Displayed"
# Output: Displayed com.app.terminal/.MainActivity: +486ms
```

### 1.5 What to Defer vs Load Immediately

| Load Immediately | Defer (background/lazy) |
|------------------|-------------------------|
| Terminal renderer core | Analytics SDKs |
| PTY/shell initialization | Crash reporting init |
| Theme/colors | Remote config fetch |
| Primary font | Non-visible tab content |
| Core UI layout | Plugin system |
| Foreground service notification | Settings sync |

Use the App Startup library to control initialization order:

```kotlin
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics {
        return Analytics.init(context) // Deferred
    }
    override fun dependencies() = emptyList<Class<out Initializer<*>>>()
}
```

---

## 2. Jetpack Compose Performance

### 2.1 Stability Annotations

Compose skips recomposition when parameters are **stable** and unchanged. A type is stable if:
- All properties are `val`
- All properties are themselves stable types
- OR the type is annotated with `@Stable`/`@Immutable`

```kotlin
// Stable: all val, all primitive/immutable types
data class TerminalTab(
    val id: String,
    val title: String,
    val isActive: Boolean
)

// UNSTABLE: List is always considered unstable
data class TabBar(
    val tabs: List<TerminalTab> // Compose can't verify List immutability
)

// FIX: Use ImmutableList
import kotlinx.collections.immutable.ImmutableList

data class TabBar(
    val tabs: ImmutableList<TerminalTab> // Now stable
)

// For types you control that are mutable but tracked:
@Stable
class TerminalState(
    val scrollback: SnapshotStateList<TerminalLine> = mutableStateListOf()
)
```

**Common unstable patterns and fixes:**

| Unstable | Fix |
|----------|-----|
| `List<T>` | `ImmutableList<T>` from `kotlinx.collections.immutable` |
| `var` properties | Use `val` + `mutableStateOf()` |
| Classes from non-Compose modules | Wrap in `@Stable` UI model |
| `Map<K,V>` | `ImmutableMap<K,V>` or `SnapshotStateMap` |

### 2.2 derivedStateOf vs remember

**`remember`**: Cache expensive computations. Recomputes when keys change.

```kotlin
// Recompute sorted list only when source changes
val sortedTabs = remember(tabs) {
    tabs.sortedBy { it.title }
}
```

**`derivedStateOf`**: Filter rapid state changes. Only recompose when the *derived* value changes, not every time the source changes.

```kotlin
val listState = rememberLazyListState()

// WITHOUT derivedStateOf: recomposes on EVERY scroll pixel
// val showScrollButton = listState.firstVisibleItemIndex > 0

// WITH derivedStateOf: recomposes only when crossing the threshold
val showScrollButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

**Rule of thumb:**
- Use `remember` when input changes = output changes (1:1)
- Use `derivedStateOf` when input changes frequently but output changes rarely (N:1)

### 2.3 LazyColumn/LazyRow for Terminal Tabs

```kotlin
@Composable
fun TerminalTabBar(
    tabs: ImmutableList<TerminalTab>,
    onTabSelect: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    LazyRow(
        modifier = modifier,
        horizontalArrangement = Arrangement.spacedBy(4.dp)
    ) {
        items(
            items = tabs,
            key = { tab -> tab.id }, // CRITICAL: stable unique key
            contentType = { "tab" }  // Enables ViewHolder-like recycling
        ) { tab ->
            TabItem(
                tab = tab,
                onSelect = { onTabSelect(tab.id) }
            )
        }
    }
}
```

**Key patterns:**
- **Always provide `key`**: Without keys, deleting 1 item from 100 causes 99 recompositions. With keys: 1 recomposition.
- **Use `contentType`**: Groups items by type for efficient composition slot reuse
- **Never use index as key** for dynamic lists

### 2.4 Avoiding Unnecessary Recompositions

**Pattern 1: Defer state reads to where they're used**

```kotlin
// BAD: Reads scroll state high in tree, recomposes everything
@Composable
fun TerminalView(scrollState: ScrollState) {
    val offset = scrollState.value // Read here = recompose whole function
    Column(modifier = Modifier.offset(y = offset.dp)) { ... }
}

// GOOD: Defer read to layout/draw phase
@Composable
fun TerminalView(scrollProvider: () -> Int) {
    Column(
        modifier = Modifier.offset {
            IntOffset(0, scrollProvider()) // Read in LAYOUT phase, skips composition
        }
    ) { ... }
}
```

**Pattern 2: Lambda-based modifiers for animations**

```kotlin
// BAD: Recomposes on every animation frame
val alpha by animateFloatAsState(if (visible) 1f else 0f)
Box(Modifier.alpha(alpha)) // Triggers composition

// GOOD: Read in draw phase only
val alpha by animateFloatAsState(if (visible) 1f else 0f)
Box(Modifier.graphicsLayer { this.alpha = alpha }) // Draw phase only
```

**Pattern 3: Stable lambda references**

```kotlin
// BAD: New lambda allocated every recomposition
items.forEach { item ->
    ItemRow(onClick = { viewModel.select(item.id) }) // New lambda each time
}

// GOOD: Remember the lambda or use method reference
items.forEach { item ->
    val onClick = remember(item.id) { { viewModel.select(item.id) } }
    ItemRow(onClick = onClick)
}
```

### 2.5 Compose Compiler Metrics

Enable compiler reports to diagnose stability:

```kotlin
// build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_metrics")
    metricsDestination = layout.buildDirectory.dir("compose_metrics")
}
```

Generated files:
- `*-composables.txt`: Lists all composables with restartable/skippable status
- `*-classes.txt`: Shows stability of classes used as parameters
- `*-composables.csv`: Machine-readable metrics

**What to look for:**

```
restartable skippable scheme("[stable]") fun TabItem(
  stable tab: TerminalTab
  stable onSelect: Function0<Unit>
)
```

If a function is `restartable` but NOT `skippable`, its parameters are unstable. Fix them.

### 2.6 Canvas Drawing Performance

For terminal text rendering with Canvas:

```kotlin
@Composable
fun TerminalCanvas(
    lines: ImmutableList<TerminalLine>,
    modifier: Modifier = Modifier
) {
    val textPaint = remember {
        android.graphics.Paint().apply {
            isAntiAlias = true
            textSize = 14.sp.value
            typeface = Typeface.MONOSPACE
        }
    }

    Canvas(modifier = modifier.fillMaxSize()) {
        // Draw in DRAW phase only - no composition overhead
        lines.forEachIndexed { index, line ->
            drawContext.canvas.nativeCanvas.drawText(
                line.text,
                0f,
                (index + 1) * lineHeight,
                textPaint
            )
        }
    }
}
```

**Canvas tips:**
- Compose Canvas IS hardware-accelerated (same as View Canvas)
- Avoid `Canvas.clipPath()` (expensive) - use BitmapShader instead
- Avoid `Canvas.drawPath()` for large animated paths (CPU-rendered, uploaded to GPU each frame)
- Use `drawRect`, `drawLine`, `drawText` (GPU-optimized primitives)
- Pre-allocate Paint objects with `remember` - never allocate in draw
- Call `Bitmap.prepareToDraw()` to pre-upload textures to GPU

### 2.7 Compose vs View Performance (2026)

| Aspect | Compose | Views |
|--------|---------|-------|
| Startup overhead | Slightly higher (Compose runtime init) | Lower initial cost |
| Steady-state rendering | Comparable (same RenderThread) | Comparable |
| Memory | Less (no View object tree) | More (full View hierarchy) |
| Recomposition efficiency | Smart skipping avoids unnecessary work | Manual invalidation required |
| Canvas drawing | Same hardware-accelerated Canvas | Same |
| Strong skipping (Kotlin 2.0.20+) | Enabled by default, significant improvement | N/A |
| Practical verdict | **Preferred for new code in 2026** | Legacy; migrate incrementally |

**Compose advantage**: Smart recomposition + strong skipping mode (default since Compose 1.6 / Kotlin 2.0.20+) means Compose automatically avoids work that View systems require manual optimization for.

---

## 3. Memory Optimization

### 3.1 Android Memory Model

- Each app gets a **fixed heap limit** that varies per device
- Typical limits: 192MB-512MB depending on device RAM
- Exceeding heap throws `OutOfMemoryError`
- System kills background apps via Low Memory Killer (LMK)

### 3.2 Check Available Heap at Runtime

```kotlin
fun getMemoryInfo(context: Context): MemoryStatus {
    val activityManager = context.getSystemService<ActivityManager>()!!
    val memoryInfo = ActivityManager.MemoryInfo()
    activityManager.getMemoryInfo(memoryInfo)

    val runtime = Runtime.getRuntime()

    return MemoryStatus(
        totalDeviceRam = memoryInfo.totalMem,
        availableDeviceRam = memoryInfo.availMem,
        isLowMemory = memoryInfo.lowMemory,
        lowMemoryThreshold = memoryInfo.threshold,
        appHeapMax = runtime.maxMemory(),
        appHeapUsed = runtime.totalMemory() - runtime.freeMemory(),
        appHeapFree = runtime.maxMemory() - (runtime.totalMemory() - runtime.freeMemory()),
        // Large heap available if declared in manifest
        largeHeapMax = activityManager.largeMemoryClass.toLong() * 1024 * 1024
    )
}

// Check before intensive operations
fun canAllocateScrollback(requiredBytes: Long): Boolean {
    val info = getMemoryInfo(context)
    return info.appHeapFree > requiredBytes * 2 // 2x safety margin
}
```

### 3.3 onTrimMemory — Proper Handling

```kotlin
class TerminalApplication : Application(), ComponentCallbacks2 {

    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)

        when {
            // App UI is hidden (user switched to another app)
            level >= TRIM_MEMORY_UI_HIDDEN -> {
                // Release UI caches (glyph cache, rendered bitmaps)
                TerminalRenderer.clearGlyphCache()
                ImageCache.trimToSize(ImageCache.size() / 2)
            }

            // App is in background, system is running low
            level >= TRIM_MEMORY_BACKGROUND -> {
                // Release non-visible terminal scrollback beyond minimum
                TerminalSessionManager.trimScrollback(keepLines = 1000)
                // Close idle database connections
                DatabasePool.releaseIdle()
            }

            // System is critically low on memory
            level >= TRIM_MEMORY_COMPLETE -> {
                // Release everything non-essential
                TerminalSessionManager.trimScrollback(keepLines = 100)
                TerminalRenderer.clearAllCaches()
                ImageCache.evictAll()
            }

            // Running but moderately low
            level >= TRIM_MEMORY_RUNNING_LOW -> {
                TerminalRenderer.trimGlyphCache(keepPercent = 0.5f)
            }
        }
    }
}
```

**Trim memory levels (ascending severity):**

| Level | Value | Meaning |
|-------|-------|---------|
| `TRIM_MEMORY_RUNNING_MODERATE` | 5 | System is moderately low; app is running |
| `TRIM_MEMORY_RUNNING_LOW` | 10 | System is getting low; app is running |
| `TRIM_MEMORY_RUNNING_CRITICAL` | 15 | System is critically low; app is running |
| `TRIM_MEMORY_UI_HIDDEN` | 20 | App's UI is no longer visible |
| `TRIM_MEMORY_BACKGROUND` | 40 | App is in LRU list background |
| `TRIM_MEMORY_MODERATE` | 60 | App is in middle of LRU list |
| `TRIM_MEMORY_COMPLETE` | 80 | App is near end of LRU list, about to be killed |

### 3.4 Bitmap/Texture Memory Management

```kotlin
// Bitmap size = width * height * bytesPerPixel
// A 1920x1080 ARGB_8888 bitmap = 1920 * 1080 * 4 = ~8MB

// RULE: Never load bitmaps larger than display area
fun loadOptimizedBitmap(res: Resources, resId: Int, reqWidth: Int, reqHeight: Int): Bitmap {
    val options = BitmapFactory.Options().apply {
        inJustDecodeBounds = true
    }
    BitmapFactory.decodeResource(res, resId, options)

    options.inSampleSize = calculateInSampleSize(options, reqWidth, reqHeight)
    options.inJustDecodeBounds = false

    return BitmapFactory.decodeResource(res, resId, options)
}

// Pre-upload textures to GPU before display
bitmap.prepareToDraw() // Android 7.0+ - triggers async GPU upload
```

### 3.5 LeakCanary for Development

```kotlin
// build.gradle.kts
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.14")
    // Auto-initializes, no code changes needed
}
```

LeakCanary 2.14+ supports Compose. It:
- Monitors Activity/Fragment/ViewModel destruction
- Dumps heap when objects aren't garbage collected
- Shows the exact reference chain causing the leak
- Provides actionable fix suggestions

### 3.6 Handling Low Memory Gracefully

```kotlin
class TerminalSessionManager {

    // Adaptive scrollback based on available memory
    fun getMaxScrollbackLines(): Int {
        val freeMemory = Runtime.getRuntime().let {
            it.maxMemory() - (it.totalMemory() - it.freeMemory())
        }
        val freeRatio = freeMemory.toFloat() / Runtime.getRuntime().maxMemory()

        return when {
            freeRatio > 0.5f -> 10_000  // Plenty of memory
            freeRatio > 0.3f -> 5_000   // Moderate
            freeRatio > 0.15f -> 2_000  // Low
            else -> 500                  // Critical
        }
    }

    // Proactive cleanup before OOM
    fun trimScrollback(keepLines: Int) {
        sessions.forEach { session ->
            session.screen.trimScrollback(keepLines)
        }
        System.gc() // Suggest GC after large deallocation
    }
}
```

### 3.7 R8 Optimization for Release Builds

```kotlin
// app/build.gradle.kts
android {
    buildTypes {
        release {
            isMinifyEnabled = true       // Code shrinking + optimization
            isShrinkResources = true     // Remove unused resources
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

**R8 optimizations (AGP 8.12+):**
- **Tree shaking**: Removes unreachable code and classes
- **Method inlining**: Eliminates function call overhead
- **Class merging**: Reduces class count, lowering memory pressure
- **Enum unboxing**: Replaces enum objects with integer constants
- **String optimization**: Deduplicates string constants
- **Resource shrinking**: Removes unreferenced resources from APK
- **DEX optimization**: Produces smaller, faster DEX files

**Always enable both `isMinifyEnabled` and `isShrinkResources` for release builds.**

---

## 4. Battery Optimization

### 4.1 Doze Mode Handling

Doze activates when the device is unplugged, stationary, and screen-off. It:
- Suspends network access
- Ignores wake locks
- Defers jobs, syncs, and alarms
- Periodically opens "maintenance windows" for pending work

**For a terminal emulator:**

```kotlin
class TerminalForegroundService : Service() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val notification = NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle("Terminal active")
            .setContentText("Session running")
            .setSmallIcon(R.drawable.ic_terminal)
            .setOngoing(true)
            .setCategory(NotificationCompat.CATEGORY_SERVICE)
            .build()

        // Foreground service keeps the process alive during Doze
        startForeground(NOTIFICATION_ID, notification)

        return START_STICKY
    }
}
```

A foreground service is the **correct approach** for a terminal emulator:
- Users expect continuous operation
- The shell process must stay alive
- The notification informs the user

### 4.2 App Standby Buckets

| Bucket | Criteria | Restrictions |
|--------|----------|--------------|
| **Active** | Currently in use, foreground activity/service | None |
| **Working Set** | Used recently, regularly | Mild job delays |
| **Frequent** | Used often but not daily | Jobs delayed, alarms limited |
| **Rare** | Rarely opened | Heavy restrictions, network ~1x/day |
| **Restricted** | Unused, excessive battery use | Maximum restrictions |

**Terminal emulator strategy:**
- Running a foreground service keeps the app in **Active** bucket
- Users who open the app regularly stay in Active/Working Set
- Never run background work without a foreground service

### 4.3 WorkManager vs AlarmManager vs Foreground Service

| Use Case | Mechanism |
|----------|-----------|
| Terminal session (continuous) | **Foreground Service** |
| Periodic session backups | **WorkManager** (deferrable, survives reboot) |
| Exact-time notifications | **AlarmManager** `setExactAndAllowWhileIdle()` |
| Auto-cleanup of old sessions | **WorkManager** periodic |

```kotlin
// Periodic session backup with WorkManager
val backupWork = PeriodicWorkRequestBuilder<SessionBackupWorker>(
    6, TimeUnit.HOURS,
    15, TimeUnit.MINUTES // flex interval
).setConstraints(
    Constraints.Builder()
        .setRequiresBatteryNotLow(true)
        .build()
).build()

WorkManager.getInstance(context).enqueueUniquePeriodicWork(
    "session_backup",
    ExistingPeriodicWorkPolicy.KEEP,
    backupWork
)
```

### 4.4 Minimizing CPU Wake-ups

```kotlin
// AVOID: Tight polling loops
while (true) {
    checkForOutput()
    Thread.sleep(10) // Wakes CPU 100x/second
}

// PREFER: Event-driven with blocking I/O
fun readTerminalOutput(fd: FileDescriptor) {
    val buffer = ByteArray(4096)
    while (isActive) {
        val bytesRead = Os.read(fd, buffer, 0, buffer.size) // Blocks, no CPU wake
        if (bytesRead > 0) {
            processOutput(buffer, bytesRead)
        }
    }
}
```

### 4.5 Screen-Off Behavior

```kotlin
class TerminalActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Register screen state receiver
        val filter = IntentFilter().apply {
            addAction(Intent.ACTION_SCREEN_OFF)
            addAction(Intent.ACTION_SCREEN_ON)
        }
        registerReceiver(screenStateReceiver, filter)
    }

    private val screenStateReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            when (intent.action) {
                Intent.ACTION_SCREEN_OFF -> {
                    // Reduce rendering to 0 FPS (no visible output)
                    terminalView.pauseRendering()
                    // Terminal process continues running via foreground service
                }
                Intent.ACTION_SCREEN_ON -> {
                    terminalView.resumeRendering()
                    terminalView.invalidate() // Redraw with latest content
                }
            }
        }
    }
}
```

### 4.6 Android 16 Battery Policies

Android 16 (Baklava, stable June 2025) changes:
- **Job execution quotas now apply even with foreground services** (new restriction)
- More accurate Doze idle detection (reduces unnecessary wake-ups)
- Better balance between battery life and real-time notifications
- Stricter enforcement of App Standby bucket restrictions

**Impact for terminal emulators:**
- The foreground service itself stays alive, but background **jobs** scheduled alongside it may be throttled
- Keep critical work in the foreground service thread, not in JobScheduler/WorkManager

### 4.7 Google Play Battery Usage Checks

To pass Google Play's battery reviews:
- Don't request battery optimization exemption unless absolutely necessary
- For a terminal emulator, the foreground service is the accepted pattern
- Avoid excessive wake locks beyond the foreground service
- Don't use `AlarmManager` for frequent periodic work (use WorkManager)
- Monitor `PowerManager.isIgnoringBatteryOptimizations()` but don't auto-request exemption

---

## 5. Rendering Performance

### 5.1 Hardware Acceleration Layers

Android uses hardware-accelerated rendering by default since API 14:
- **Display Lists**: UI operations recorded as GPU commands
- **RenderNode**: Each View/composable has a RenderNode containing its display list
- **Hardware Layers**: `View.LAYER_TYPE_HARDWARE` caches a View's rendering as a GPU texture

```kotlin
// For terminal: Use hardware layer during animations
Modifier.graphicsLayer {
    // Rendered to GPU texture, animations don't re-draw content
    shadowElevation = elevation
    translationY = offsetY
    alpha = contentAlpha
}
```

**Avoid** `LAYER_TYPE_SOFTWARE` (forces CPU rendering) unless you need software-only Canvas operations.

### 5.2 RenderThread Architecture

Android uses a **dual-thread rendering pipeline**:

```
UI Thread (Main Thread)
├── Process input events
├── Run Choreographer callbacks
├── Execute Compose composition
├── Record drawing commands → DisplayList
└── Sync DisplayList to RenderThread

RenderThread (Native)
├── Receives DisplayList from UI Thread
├── Executes GPU draw commands
├── Manages OpenGL/Vulkan context
├── Handles GPU texture uploads
└── Submits frame buffer to SurfaceFlinger
```

**Key insight**: UI Thread can start the next frame while RenderThread finishes the current one. This is why 16ms budget is per-thread, not total.

**BlastBufferQueue (Android 11+)**: RenderThread submits to SurfaceFlinger via producer-consumer model, reducing UI thread blocking.

### 5.3 Frame Timing with Choreographer

```kotlin
// Monitor frame timing
val choreographer = Choreographer.getInstance()

choreographer.postFrameCallback(object : Choreographer.FrameCallback {
    private var lastFrameTimeNanos = 0L

    override fun doFrame(frameTimeNanos: Long) {
        if (lastFrameTimeNanos > 0) {
            val frameDurationMs = (frameTimeNanos - lastFrameTimeNanos) / 1_000_000f
            if (frameDurationMs > 16.67f) {
                Log.w("Perf", "Janky frame: ${frameDurationMs}ms")
            }
        }
        lastFrameTimeNanos = frameTimeNanos
        choreographer.postFrameCallback(this) // Continue monitoring
    }
})
```

**Frame deadlines by refresh rate:**

| Refresh Rate | Frame Budget | Miss by 1ms = |
|--------------|-------------|----------------|
| 60 Hz | 16.67ms | Dropped frame |
| 90 Hz | 11.11ms | Dropped frame |
| 120 Hz | 8.33ms | Dropped frame |

Choreographer enforces strict VSYNC cadence. If you miss the deadline by even 1ms, the entire frame is dropped (not displayed late).

### 5.4 Jank Detection and Debugging

**Frame classification:**

| Type | Duration | User Impact |
|------|----------|-------------|
| Normal frame | < 16ms | Smooth |
| Slow frame | 16ms - 700ms | Visible stutter |
| Frozen frame | > 700ms | App appears stuck |
| ANR | > 5s | "App Not Responding" dialog |

**Tools for detection:**

```bash
# Profile GPU rendering (on device)
adb shell setprop debug.hwui.profile true

# Dump frame stats
adb shell dumpsys gfxinfo com.app.terminal

# FrameMetricsAggregator (in code)
val aggregator = FrameMetricsAggregator()
aggregator.add(activity)
// Later:
val metrics = aggregator.metrics
// Check TOTAL_DURATION bucket for frames > 16ms
```

### 5.5 GPU Overdraw Analysis

Enable in Developer Options: "Debug GPU overdraw" -> "Show overdraw areas"

| Color | Overdraw Count | Action |
|-------|----------------|--------|
| No color | 0x (drawn once) | Ideal |
| Blue | 1x | Acceptable |
| Green | 2x | Investigate |
| Pink | 3x | Fix it |
| Red | 4x+ | Critical |

**Terminal-specific tips:**
- Don't set background on both terminal container AND terminal canvas
- Use `Modifier.drawBehind` instead of separate background + content layers
- For cursor blink: only invalidate the cursor region, not the entire terminal

### 5.6 SurfaceView for Terminal Rendering

For high-performance terminal rendering, consider SurfaceView:

```kotlin
class TerminalSurfaceView(context: Context) : SurfaceView(context),
    SurfaceHolder.Callback {

    private val renderThread = HandlerThread("TerminalRender").apply { start() }
    private val renderHandler = Handler(renderThread.looper)

    init {
        holder.addCallback(this)
        // SurfaceView renders on its own surface, composited by SurfaceFlinger
        // No overdraw with the app's main surface
    }

    fun drawTerminal(lines: List<TerminalLine>) {
        renderHandler.post {
            val canvas = holder.lockCanvas() ?: return@post
            try {
                // Draw on background thread - doesn't block UI
                canvas.drawColor(Color.BLACK)
                lines.forEachIndexed { i, line ->
                    canvas.drawText(line.text, 0f, (i + 1) * lineHeight, textPaint)
                }
            } finally {
                holder.unlockCanvasAndPost(canvas)
            }
        }
    }
}
```

**SurfaceView advantages for terminal:**
- Renders on its own surface (SurfaceFlinger composites directly)
- Can draw on a background thread (doesn't block UI thread)
- Double/triple buffered automatically
- No overdraw with the app's main UI layer

**SurfaceView disadvantages:**
- Can't apply Compose modifiers (alpha, clip, transform) directly
- Z-ordering is limited (always below or above app surface)
- More complex lifecycle management

### 5.7 VSYNC and Frame Pacing

```
VSYNC Timeline (120Hz = 8.33ms per frame):

vsync-app:  |-------|-------|-------|-------|
UI Thread:  [comp+layout][  ][comp+layout][ ]
RenderThread:     [draw][     ][draw][     ]
vsync-sf:     |-------|-------|-------|-------|
SurfaceFlinger:   [comp][     ][comp][     ]
Display:             |-------|-------|-------|
```

**Triple buffering**: App can work on frame N+2 while RenderThread finishes N+1 and display shows N. This prevents a single slow frame from cascading into multi-frame jank.

**VSYNC offsets**: On 120Hz with 3ms offset, the app receives VSYNC first, completes rendering, then SurfaceFlinger composites. This reduces end-to-end latency by ~50%.

**Android Dynamic Performance Framework (ADPF):**

```kotlin
// Use Performance Hint API for CPU/GPU scheduling (API 31+)
val hintManager = getSystemService<PerformanceHintManager>()
val session = hintManager?.createHintSession(
    intArrayOf(Process.myTid()), // Thread IDs
    16_000_000L // Target duration in nanoseconds (16ms for 60fps)
)

// After each frame, report actual duration
session?.reportActualWorkDuration(actualFrameTimeNanos)
```

This tells the system to ramp CPU/GPU appropriately - aggressive for demanding frames, power-efficient for simple ones.

---

## 6. Process and Thread Management

### 6.1 Thread Pools on Android

```kotlin
// Coroutines dispatchers (recommended)
Dispatchers.Main     // UI thread (single thread)
Dispatchers.Default  // CPU work (threads = number of cores)
Dispatchers.IO       // I/O work (up to 64 threads)

// Custom dispatcher for terminal I/O
val terminalDispatcher = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors().coerceAtMost(4)
).asCoroutineDispatcher()
```

### 6.2 Coroutines Dispatcher Configuration

```kotlin
// For terminal: Configure dispatchers based on work type
class TerminalCoroutineConfig {

    // Terminal output processing - dedicated thread per session
    val outputDispatcher = Executors.newCachedThreadPool { runnable ->
        Thread(runnable, "terminal-output").apply {
            isDaemon = true
            priority = Thread.MAX_PRIORITY - 1 // High priority for responsiveness
        }
    }.asCoroutineDispatcher()

    // Terminal input - single thread to maintain order
    val inputDispatcher = Executors.newSingleThreadExecutor { runnable ->
        Thread(runnable, "terminal-input").apply {
            isDaemon = true
        }
    }.asCoroutineDispatcher()

    // Background operations (settings, history)
    val backgroundDispatcher = Dispatchers.IO.limitedParallelism(2)
}
```

### 6.3 Native Thread Management (Rust on Android)

```rust
// In Rust native library (via JNI)
use std::thread;
use nix::sched::{sched_setaffinity, CpuSet};
use nix::unistd::Pid;

pub fn spawn_terminal_thread(cpu_mask: u64) -> thread::JoinHandle<()> {
    thread::Builder::new()
        .name("terminal-pty".to_string())
        .stack_size(256 * 1024) // 256KB stack (minimal for Android)
        .spawn(move || {
            // Set CPU affinity to performance cores
            let mut cpu_set = CpuSet::new();
            for i in 0..8 {
                if (cpu_mask >> i) & 1 == 1 {
                    cpu_set.set(i).ok();
                }
            }
            sched_setaffinity(Pid::from_raw(0), &cpu_set).ok();

            // Set thread priority
            unsafe {
                libc::setpriority(libc::PRIO_PROCESS, 0, -10); // Higher priority
            }

            // Terminal processing loop
            terminal_loop();
        })
        .expect("Failed to spawn terminal thread")
}
```

**Note (Android 12+):** Prefer the **Performance Hint API** over manual CPU affinity. It lets the system manage core assignment dynamically based on thermal state and workload:

```kotlin
// Kotlin side: register Rust threads with PerformanceHintManager
val hintManager = getSystemService<PerformanceHintManager>()
val session = hintManager?.createHintSession(
    intArrayOf(rustThreadTid1, rustThreadTid2),
    targetDurationNanos
)
```

### 6.4 HandlerThread for Background Work

```kotlin
// Dedicated thread for terminal rendering pipeline
class TerminalRenderThread : HandlerThread("TerminalRender", THREAD_PRIORITY_DISPLAY) {

    private lateinit var handler: Handler

    override fun onLooperPrepared() {
        handler = Handler(looper)
    }

    fun postRenderTask(task: Runnable) {
        handler.post(task)
    }

    fun postRenderTaskDelayed(task: Runnable, delayMs: Long) {
        handler.postDelayed(task, delayMs)
    }
}
```

### 6.5 Priority and Nice Values

| `Process.setThreadPriority()` Value | Nice Value | Use Case |
|--------------------------------------|------------|----------|
| `THREAD_PRIORITY_URGENT_DISPLAY` (-8) | -8 | Terminal rendering |
| `THREAD_PRIORITY_DISPLAY` (-4) | -4 | UI updates |
| `THREAD_PRIORITY_DEFAULT` (0) | 0 | Normal work |
| `THREAD_PRIORITY_BACKGROUND` (10) | 10 | Logging, analytics |
| `THREAD_PRIORITY_LOWEST` (19) | 19 | Housekeeping |

```kotlin
// Set on background thread
Process.setThreadPriority(Process.THREAD_PRIORITY_URGENT_DISPLAY)
```

**Control groups (cgroups):**
- **Foreground group**: ~95% of CPU time
- **Background group**: ~5% of CPU time
- All threads of background apps are moved to background cgroup automatically

### 6.6 CPU Affinity on big.LITTLE

Typical ARM big.LITTLE layout:
- Cores 0-3: LITTLE (efficiency, lower clock)
- Cores 4-6: big (performance, higher clock)
- Core 7: Prime/X (highest performance, single-threaded peak)

```kotlin
// Query core topology
fun getPerformanceCores(): IntArray {
    val cores = mutableListOf<Int>()
    val numCores = Runtime.getRuntime().availableProcessors()
    for (i in 0 until numCores) {
        val maxFreq = File("/sys/devices/system/cpu/cpu$i/cpufreq/cpuinfo_max_freq")
            .readText().trim().toLongOrNull() ?: 0L
        if (maxFreq > 2_000_000) { // > 2GHz = performance core
            cores.add(i)
        }
    }
    return cores.toIntArray()
}
```

**Modern recommendation**: Use Performance Hint API instead of manual affinity. The system knows the thermal state and can make better scheduling decisions.

---

## 7. Testing Performance

### 7.1 Macrobenchmark Library

```kotlin
// benchmarks/build.gradle.kts
plugins {
    id("com.android.test")
}

dependencies {
    implementation("androidx.benchmark:benchmark-macro-junit4:1.3.3")
    implementation("androidx.test.ext:junit:1.2.1")
    implementation("androidx.test.uiautomator:uiautomator:2.3.0")
}

android {
    targetProjectPath = ":app"
    experimentalProperties["android.experimental.self-instrumenting"] = true
}
```

```kotlin
@RunWith(AndroidJUnit4::class)
class TerminalBenchmarks {

    @get:Rule
    val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = benchmarkRule.measureRepeated(
        packageName = PACKAGE_NAME,
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }

    @Test
    fun scrollTerminal() = benchmarkRule.measureRepeated(
        packageName = PACKAGE_NAME,
        metrics = listOf(FrameTimingMetric()),
        iterations = 5,
        startupMode = StartupMode.WARM
    ) {
        startActivityAndWait()
        val terminal = device.findObject(By.res("terminal_output"))
        terminal.fling(Direction.DOWN)
        terminal.fling(Direction.DOWN)
        terminal.fling(Direction.UP)
    }

    @Test
    fun tabSwitching() = benchmarkRule.measureRepeated(
        packageName = PACKAGE_NAME,
        metrics = listOf(FrameTimingMetric()),
        iterations = 5,
        startupMode = StartupMode.WARM
    ) {
        startActivityAndWait()
        // Measure frame timing during tab switches
        repeat(5) {
            device.findObject(By.res("new_tab_button")).click()
            device.waitForIdle()
        }
    }
}
```

**Macrobenchmark v3 (2025) features:**
- AI-based Baseline Profile hints
- Compose LazyColumn/LazyGrid precision benchmarking
- Automatic startup mode detection

### 7.2 Baseline Profiles Automation

```yaml
# .github/workflows/baseline-profiles.yml
name: Generate Baseline Profiles
on:
  push:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1' # Weekly Monday 2AM

jobs:
  generate-profiles:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'

      # Use Gradle Managed Devices or connected device
      - name: Generate Baseline Profiles
        run: ./gradlew :app:generateBaselineProfile
        env:
          ANDROID_SERIAL: ${{ secrets.DEVICE_SERIAL }}

      - name: Commit profiles
        run: |
          git add app/src/main/baselineProfiles/
          git commit -m "chore: update baseline profiles" || true
          git push
```

### 7.3 CI Performance Regression Testing

```kotlin
// In CI, compare benchmark results against baseline
@Test
fun startupRegression() = benchmarkRule.measureRepeated(
    packageName = PACKAGE_NAME,
    metrics = listOf(StartupTimingMetric()),
    iterations = 15, // More iterations for statistical significance
    startupMode = StartupMode.COLD
) {
    pressHome()
    startActivityAndWait()
}
```

**CI integration tips:**
- Run on consistent hardware (same device model)
- Use median values, not min/max
- Set regression thresholds: fail if startup > 10% slower than baseline
- Store results in a time-series database for trend analysis
- Minimum 10 iterations for statistically meaningful results

### 7.4 Perfetto Traces

```bash
# Record a Perfetto trace
adb shell perfetto \
    -c - --txt \
    -o /data/misc/perfetto-traces/trace.perfetto-trace \
    <<EOF
buffers: {
    size_kb: 63488
    fill_policy: RING_BUFFER
}
data_sources: {
    config {
        name: "linux.ftrace"
        ftrace_config {
            ftrace_events: "sched/sched_switch"
            ftrace_events: "power/suspend_resume"
            ftrace_events: "sched/sched_wakeup"
            atrace_categories: "view"
            atrace_categories: "gfx"
            atrace_categories: "input"
            atrace_apps: "com.app.terminal"
        }
    }
}
duration_ms: 10000
EOF

# Pull and analyze
adb pull /data/misc/perfetto-traces/trace.perfetto-trace
# Open at https://ui.perfetto.dev
```

**Perfetto captures:**
- Kernel scheduling (which thread runs on which core)
- CPU frequency changes
- Frame timeline (FrameTimeline track)
- Jank classification (AppDeadlineMissed, SfCpuDeadlineMissed, etc.)
- Binder transactions
- Memory events

### 7.5 GPU Profiling Tools

| Tool | What It Measures | When to Use |
|------|------------------|-------------|
| **Profile GPU Rendering** (on device) | Per-frame render time bars | Quick visual check |
| **GPU Overdraw** (on device) | Pixel redraw count | Layout optimization |
| **Android GPU Inspector (AGI)** | Vulkan/GLES frame analysis | Deep GPU debugging |
| **Perfetto GPU tracks** | GPU scheduling, fence timing | System-level analysis |
| **`dumpsys gfxinfo`** | Frame stats histogram | CI/automated testing |

```bash
# Quick GPU stats
adb shell dumpsys gfxinfo com.app.terminal framestats

# Reset stats
adb shell dumpsys gfxinfo com.app.terminal reset
```

---

## 8. Real-World Performance Targets

### 8.1 FPS Targets

| Scenario | Target FPS | Frame Budget |
|----------|-----------|--------------|
| Terminal text scrolling | 60 fps minimum | 16.67ms |
| Tab switching animation | 90 fps | 11.11ms |
| Touch-follow scrolling | Match display refresh rate | 8.33ms @120Hz |
| Static terminal (no output) | 0 fps (no rendering) | Save battery |
| Cursor blink | 2 fps (only cursor region) | Minimal |

**User perception thresholds:**
- **60 fps**: Smooth for most interactions
- **90 fps**: Noticeably smoother for scroll/swipe
- **120 fps**: Premium feel, diminishing returns above this
- **< 45 fps**: Users perceive as "laggy"
- **> 3-4% janky frames**: User-visible jank

### 8.2 Touch Latency Thresholds

| Latency | Perception |
|---------|------------|
| < 50ms | Instantaneous, feels like direct manipulation |
| 50-100ms | Responsive, acceptable |
| 100-200ms | Noticeable delay, tolerable |
| > 200ms | Sluggish, poor quality |

**For terminal:**
- Keypress to character display: **< 50ms** (critical for typing feel)
- Touch to scroll response: **< 16ms** (next frame)
- Tab switch animation start: **< 100ms**

### 8.3 Scroll Smoothness Metrics

| Metric | Target | Description |
|--------|--------|-------------|
| Janky frames | < 3% | Frames exceeding deadline |
| 95th percentile frame time | < 20ms | @60Hz |
| 99th percentile frame time | < 32ms | No double-frame drops |
| Frozen frames | 0 | No frame > 700ms |
| Frame time variance | < 3ms std dev | Consistent pacing |

### 8.4 App Size Impact on Install Rates

| APK Size | Impact |
|----------|--------|
| < 10MB | Optimal conversion rate |
| 10-30MB | Good, minimal impact |
| 30-50MB | Measurable decrease |
| 50-100MB | Significant drop in emerging markets |
| Every +6MB | ~1% decrease in install conversion |
| > 200MB | Google Play warns users on mobile data |

**Terminal emulator targets:**
- APK size: < 15MB (R8 shrunk, split by ABI)
- AAB on Play Store: < 20MB per configuration
- Use Android App Bundle format (per-device APKs)
- Split native libraries by ABI (`arm64-v8a`, `armeabi-v7a`)

### 8.5 Crash-Free Rate Targets

| Tier | Crash-Free Sessions | ANR Rate |
|------|---------------------|----------|
| **Minimum viable** | 99.5% | < 0.47% |
| **Good** | 99.9% | < 0.2% |
| **Market-leading (2026)** | 99.99% | < 0.1% |
| **Google Play "bad behavior"** | < 99.5% | > 0.47% |

**Google Play enforces:**
- Apps with > 1.09% crash rate get flagged as "bad behavior"
- Apps with > 0.47% ANR rate get flagged
- Flagged apps lose ranking and visibility

---

## Quick Reference: Performance Checklist

### Before Release

- [ ] R8 minification enabled (`isMinifyEnabled = true`)
- [ ] Resource shrinking enabled (`isShrinkResources = true`)
- [ ] Baseline Profiles generated and packaged
- [ ] Startup Profile generated for DEX layout optimization
- [ ] ProGuard rules verified (no crashes in release build)
- [ ] LeakCanary audit complete (0 leaks)
- [ ] Macrobenchmark startup test passes (< 500ms cold TTID)
- [ ] Macrobenchmark scroll test passes (< 3% janky frames)
- [ ] APK size verified (< 15MB per ABI)
- [ ] `reportFullyDrawn()` called correctly

### Compose-Specific

- [ ] Compiler metrics show all critical composables are **skippable**
- [ ] `ImmutableList`/`ImmutableMap` used for collection parameters
- [ ] `derivedStateOf` used for scroll-position-dependent state
- [ ] LazyColumn/LazyRow items have stable `key`
- [ ] No backwards writes in composition
- [ ] Lambda-based modifiers used for animated properties
- [ ] State reads deferred to lowest possible scope

### Runtime Monitoring

- [ ] `onTrimMemory()` properly releases caches at each level
- [ ] Foreground service notification active during terminal sessions
- [ ] Screen-off pauses rendering
- [ ] Scrollback adapts to available memory
- [ ] Performance Hint API used for critical threads (API 31+)

---

## Sources

### Official Android Documentation
- [App Startup Time](https://developer.android.com/topic/performance/vitals/launch-time)
- [Best Practices for App Optimization](https://developer.android.com/topic/performance/appstartup/best-practices)
- [Baseline Profiles Overview](https://developer.android.com/topic/performance/baselineprofiles/overview)
- [Use Baseline Profiles with Compose](https://developer.android.com/develop/ui/compose/performance/baseline-profiles)
- [Jetpack Compose Performance](https://developer.android.com/develop/ui/compose/performance)
- [Stability in Compose](https://developer.android.com/develop/ui/compose/performance/stability)
- [Strong Skipping Mode](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)
- [Compose Best Practices](https://developer.android.com/develop/ui/compose/performance/bestpractices)
- [Manage Your App's Memory](https://developer.android.com/topic/performance/memory)
- [Slow Rendering](https://developer.android.com/topic/performance/vitals/render)
- [Doze and App Standby](https://developer.android.com/training/monitoring-device-state/doze-standby)
- [Power Management Limits](https://developer.android.com/topic/performance/power/power-details)
- [Better Performance Through Threading](https://developer.android.com/topic/performance/threads)
- [Macrobenchmark Overview](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
- [Splash Screens](https://developer.android.com/develop/ui/views/launch/splash-screen)
- [Enable App Optimization with R8](https://developer.android.com/build/shrink-code)
- [Reduce APK Size](https://developer.android.com/topic/performance/reduce-apk-size)
- [Inspect GPU Rendering](https://developer.android.com/topic/performance/rendering/inspect-gpu-rendering)
- [Graphics in Compose](https://developer.android.com/develop/ui/compose/graphics/draw/overview)
- [ADPF Optimization](https://developer.android.com/games/optimize/adpf)
- [Performance Hint API](https://source.android.com/docs/core/perf/performance-hint-api)
- [Frame Pacing](https://source.android.com/docs/core/graphics/frame-pacing)
- [Compare Compose and View Metrics](https://developer.android.com/develop/ui/compose/migrate/compare-metrics)
- [App Startup Analysis and Optimization](https://developer.android.com/topic/performance/appstartup/analysis-optimization)

### Engineering Case Studies
- [Meta: Accelerating Android Apps with Baseline Profiles (Oct 2025)](https://engineering.fb.com/2025/10/01/android/accelerating-our-android-apps-with-baseline-profiles/)
- [Google: Improving App Startup from Facebook App](https://android-developers.googleblog.com/2021/11/improving-app-startup-facebook-app.html)
- [Google: Leveling Guide for Performance Journey (Nov 2025)](https://android-developers.googleblog.com/2025/11/leveling-guide-for-your-performance.html)
- [Google: Deeper Performance Considerations (Nov 2025)](https://android-developers.googleblog.com/2025/11/deeper-performance-considerations.html)
- [Google: Shrinking APKs, Growing Installs](https://medium.com/googleplaydev/shrinking-apks-growing-installs-5d3fcba23ce2)
- [Delivery Hero: Baseline Profiles](https://deliveryhero.jobs/blog/boost-your-android-apps-performance-with-baseline-profiles/)
- [STRV: Baseline Profiles](https://www.strv.com/blog/boosting-android-performance-with-baseline-profiles)

### Technical Deep Dives
- [Android Perfetto Series: Choreographer Rendering Flow](https://androidperformance.com/en/2025/03/26/Android-Perfetto-05-Chorergrapher/)
- [Android Perfetto Series: MainThread and RenderThread](https://androidperformance.com/en/2025/08/02/Android-Perfetto-07-MainThread-And-RenderThread/)
- [Android Perfetto Series: VSYNC Mechanism](https://androidperformance.com/en/2025/08/05/Android-Perfetto-08-Vsync/)
- [Hardware Acceleration Principles and Limits](https://www.suleimanov.com/android/ui/hardware_acceleration_android_principles_and_limits/)
- [Android Render Architecture: RenderThread, SurfaceView, Choreographer](https://www.suleimanov.com/android/ui/android_renderthread_surfaceview_textureview_layers/)
- [Thread Scheduling in Android](https://www.androiddesignpatterns.com/2014/01/thread-scheduling-in-android.html)
- [Booking.com: Thread Priorities](https://medium.com/booking-com-development/how-do-thread-priorities-affect-your-android-app-10809be4ed9f)
- [Compose Performance Curated Articles](https://github.com/skydoves/compose-performance)

### Community and Guides
- [LazyColumn Performance Optimization: key, contentType](https://dev.to/myougatheaxo/lazycolumn-performance-optimization-key-contenttype-recomposition-control-5h3b)
- [Compose Recomposition at Scale: Strong Skipping Mode](https://dev.to/software_mvp-factory/jetpack-compose-recomposition-at-scale-how-strong-skipping-mode-changes-the-stability-rules-you-4a80)
- [LeakCanary](https://square.github.io/leakcanary/)
- [R8 Keep Rules (Nov 2025)](https://android-developers.googleblog.com/2025/11/configure-and-troubleshoot-r8-keep-rules.html)
- [Macrobenchmark with Baseline Profiles Codelab](https://developer.android.com/codelabs/android-baseline-profiles-improve)
- [Mobile App Performance Metrics 2026](https://medium.com/@testwithblake/top-mobile-app-performance-metrics-every-product-team-should-monitor-in-2026-bb7cc4f45136)
- [App Startup Complete Guide 2026](https://www.digia.tech/post/app-startup-time-performance-guide)
