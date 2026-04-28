# Modular Architecture Research for Android Terminal App

## 1. Modular Architecture: Core Modules

A terminal app se descompone naturalmente en 7 modulos independientes con contratos bien definidos entre ellos.

### a) Terminal Emulation Engine (Parser + State Machine)

**Responsabilidad:** Interpretar secuencias de escape VT100/xterm, mantener el estado del terminal (cursor, atributos, modos), gestionar el buffer de pantalla.

**Interfaz propuesta (Kotlin):**
```kotlin
interface TerminalEngine {
    val buffer: TerminalBufferReader
    val cursorRow: Int
    val cursorCol: Int
    val title: String?

    fun processInput(data: ByteArray, offset: Int, length: Int)
    fun resize(columns: Int, rows: Int, cellWidth: Int, cellHeight: Int)
    fun reset()

    // Callbacks
    fun setListener(listener: TerminalEngineListener)
}

interface TerminalEngineListener {
    fun onScreenChanged()
    fun onTitleChanged(title: String)
    fun onBell()
    fun onColorSchemeChanged()
    fun onCopyToClipboard(text: String)
    fun onPasteFromClipboard()
}

interface TerminalBufferReader {
    val activeRows: Int
    val totalRows: Int
    val columns: Int
    fun getLine(row: Int): CharSequence
    fun getStyleAt(row: Int, col: Int): Long
}
```

**Implementaciones posibles:**
- `TermuxTerminalEngine` - Wrapper sobre `com.termux.terminal.TerminalEmulator` (Java, probado)
- `RustTerminalEngine` - Wrapper JNI sobre `alacritty_terminal` o `vte` (futuro, alto rendimiento)
- `JediTermEngine` - Wrapper sobre JediTerm de JetBrains (Java/Kotlin, alternativa)

### b) PTY Management (Process Spawning, I/O)

**Responsabilidad:** Crear pseudo-terminales, lanzar procesos shell, manejar I/O bidireccional.

**Interfaz propuesta:**
```kotlin
interface PtyManager {
    fun createSession(config: PtyConfig): PtySession
}

data class PtyConfig(
    val command: String,
    val cwd: String,
    val args: Array<String>,
    val env: Map<String, String>,
    val initialRows: Int,
    val initialCols: Int,
    val cellWidth: Int,
    val cellHeight: Int
)

interface PtySession : Closeable {
    val pid: Int
    val isRunning: Boolean

    fun write(data: ByteArray, offset: Int, length: Int)
    fun resize(rows: Int, cols: Int, cellWidth: Int, cellHeight: Int)
    fun setOutputCallback(callback: (ByteArray, Int, Int) -> Unit)
    fun setExitCallback(callback: (exitCode: Int) -> Unit)
    fun terminate()
}
```

**Implementaciones posibles:**
- `TermuxPtyManager` - Usa `JNI.createSubprocess()` de Termux (C nativo, probado)
- `RustPtyManager` - Wrapper sobre un crate Rust (futuro)

**Nota critica:** En Termux actual, `TerminalSession` mezcla PTY + Emulation. Para modularizar, hay que separar la creacion del PTY (`JNI.createSubprocess`) del procesamiento de escape sequences (`TerminalEmulator.processInput`).

### c) Rendering Layer (Canvas, OpenGL, Custom)

**Responsabilidad:** Dibujar el contenido del terminal en pantalla. Convertir el buffer del emulador en pixels.

**Interfaz propuesta:**
```kotlin
interface TerminalRenderer {
    val fontMetrics: FontMetrics
    fun render(
        canvas: Any,  // Canvas, GL surface, etc.
        buffer: TerminalBufferReader,
        cursorRow: Int,
        cursorCol: Int,
        topRow: Int,
        colorScheme: ColorScheme
    )
    fun measureText(text: String): Float
    fun updateFont(typeface: Any, size: Float)
}

data class FontMetrics(
    val charWidth: Float,
    val lineHeight: Int,
    val ascent: Int
)
```

**Implementaciones posibles:**
- `CanvasRenderer` - Actual implementacion de Termux (`TerminalRenderer.java` usa Android Canvas + Paint)
- `OpenGLRenderer` - GPU-accelerated (como Alacritty, via GLSurfaceView)
- `VulkanRenderer` - Futuro, maximo rendimiento
- `ComposeCanvasRenderer` - Usando `Canvas` de Compose directamente

### d) UI Layer (Compose, Views, Custom)

**Responsabilidad:** Layout, input handling, gestos, barra de extra-keys, drawer, settings.

**Separacion clave:** La UI no debe saber como funciona el terminal internamente. Solo consume la interfaz `TerminalEngine` y delega rendering a `TerminalRenderer`.

**Implementacion actual:** `TerminalView` (Android View custom) maneja todo: input, gestos, rendering, IME, cursor blinking, text selection.

**Implementacion futura con Compose:**
```kotlin
@Composable
fun TerminalScreen(
    session: TerminalSessionManager,
    renderer: TerminalRenderer,
    modifier: Modifier = Modifier
) {
    // AndroidView wrapping TerminalView (fase 1)
    // O Compose Canvas nativo (fase 2)
    AndroidView(
        factory = { context ->
            TerminalView(context, null).apply {
                // Configure
            }
        },
        update = { view ->
            // Update on recomposition
        },
        modifier = modifier
    )
}
```

### e) Package Management

**Responsabilidad:** Instalar, actualizar, remover paquetes del entorno.

**Interfaz propuesta:**
```kotlin
interface PackageManager {
    suspend fun install(packageName: String): Result<Unit>
    suspend fun remove(packageName: String): Result<Unit>
    suspend fun update(packageName: String): Result<Unit>
    suspend fun search(query: String): List<PackageInfo>
    suspend fun listInstalled(): List<PackageInfo>
    fun getRepositories(): List<Repository>
}
```

**Implementaciones:** `AptPackageManager` (Termux actual), `ApkPackageManager` (Alpine/postmarketOS style), etc.

### f) AI Integration

**Responsabilidad:** Proporcionar asistencia AI contextual al terminal.

**Interfaz propuesta:**
```kotlin
interface AIProvider {
    suspend fun complete(context: TerminalContext): String
    suspend fun explain(command: String): String
    suspend fun suggest(partialInput: String): List<String>
    fun isAvailable(): Boolean
}

interface MCPClient {
    suspend fun listTools(): List<MCPTool>
    suspend fun callTool(name: String, args: Map<String, Any>): MCPResult
    suspend fun listResources(): List<MCPResource>
}
```

**Implementaciones:** `CloudAIProvider` (Claude, GPT), `LocalAIProvider` (on-device), `MCPBridgeProvider` (via MCP servers).

### g) Bootstrap/Filesystem

**Responsabilidad:** Inicializar el sistema de archivos, descargar bootstrap, configurar $PREFIX.

**Interfaz propuesta:**
```kotlin
interface BootstrapManager {
    suspend fun isBootstrapped(): Boolean
    suspend fun bootstrap(variant: BootstrapVariant): Result<Unit>
    suspend fun getPrefix(): File
    fun getArchitecture(): String
}
```

---

## 2. Termux terminal-emulator como Modulo

### Estado Actual

El modulo `terminal-emulator` de Termux **ya es un modulo Gradle separado** y esta publicado como libreria Maven:

```
groupId: com.termux
artifactId: terminal-emulator
version: 0.118.0
```

### Dependencias (Minimas)

```gradle
dependencies {
    implementation "androidx.annotation:annotation:1.9.0"
    testImplementation "junit:junit:4.13.2"
}
```

Solo depende de `androidx.annotation`. Es practicamente autosuficiente.

### Componente Nativo

Incluye codigo C nativo (`src/main/jni/`) para PTY management via NDK:
- `JNI.createSubprocess()` - Crea pseudo-terminal
- `JNI.setPtyWindowSize()` - Redimensiona PTY
- `JNI.waitFor()` - Espera finalizacion del proceso
- `JNI.close()` - Cierra file descriptor

### API Publica Expuesta

| Clase | Rol |
|-------|-----|
| `TerminalSession` | Sesion completa (PTY + Emulador). Entry point principal |
| `TerminalEmulator` | Parser de VT100/xterm, state machine, modos |
| `TerminalBuffer` | Buffer circular con historial (transcript) |
| `TerminalRow` | Una linea del buffer con texto y estilos |
| `TerminalOutput` | Clase abstracta para callbacks del emulador |
| `TerminalSessionClient` | Interfaz de callbacks (titulo, bell, colores, clipboard) |
| `TerminalColorScheme` | Esquema de 256 colores |
| `TextStyle` | Constantes de estilo (bold, italic, underline, colors) |
| `KeyHandler` | Mapeo de teclas a secuencias de escape |
| `WcWidth` | Anchos de caracteres Unicode (full-width CJK) |
| `JNI` | Metodos nativos para PTY (package-private) |

### Uso como Dependencia

**Via JitPack:**
```gradle
implementation 'com.github.termux.termux-app:terminal-emulator:v0.118.1'
```

**Via modulo local (recomendado para desarrollo):**
```gradle
implementation project(":terminal-emulator")
```

### Wrapper Kotlin para Futuro Reemplazo

```kotlin
// Wrapper that adapts Termux's TerminalSession to our interface
class TermuxSessionAdapter(
    private val termuxSession: TerminalSession
) : TerminalEngine {

    override val buffer: TerminalBufferReader
        get() = TermuxBufferAdapter(termuxSession.emulator.screen)

    override val cursorRow: Int
        get() = termuxSession.emulator.cursorRow

    override val cursorCol: Int
        get() = termuxSession.emulator.cursorCol

    override val title: String?
        get() = termuxSession.title

    override fun processInput(data: ByteArray, offset: Int, length: Int) {
        // TermuxSession handles this internally via its IO threads
        // This method is for direct emulator feeding
        termuxSession.emulator.processInput(data, offset, length)
    }

    override fun resize(columns: Int, rows: Int, cellWidth: Int, cellHeight: Int) {
        termuxSession.updateSize(columns, rows, cellWidth, cellHeight)
    }

    override fun reset() {
        termuxSession.emulator.reset()
    }
}
```

**Ventaja clave:** Al usar el wrapper, cuando en el futuro querramos cambiar a un emulador Rust, solo cambiamos la implementacion del wrapper sin tocar el resto de la app.

---

## 3. Termux terminal-view como Modulo

### Estado Actual

Tambien es un modulo Gradle separado:

```gradle
groupId: com.termux
artifactId: terminal-view
version: 0.118.0
```

### Dependencias

```gradle
dependencies {
    implementation "androidx.annotation:annotation:1.9.0"
    api project(":terminal-emulator")  // Nota: usa 'api', expone transitivamente
}
```

Depende de `terminal-emulator` con scope `api`, lo que significa que cualquier modulo que dependa de `terminal-view` tambien tiene acceso a `terminal-emulator`.

### Componentes

| Clase | Rol |
|-------|-----|
| `TerminalView` | View custom que extiende `android.view.View`. Maneja rendering, input, IME, gestos |
| `TerminalRenderer` | Rendering con Android Canvas + Paint. Dibuja glyphs, cursor, colores |
| `TerminalViewClient` | Interfaz de callbacks para eventos de UI (teclas, gestos, escala) |
| `GestureAndScaleRecognizer` | Reconocimiento de gestos tactiles y pinch-to-zoom |
| `TextSelectionCursorController` | Seleccion de texto con handles |

### Uso con Jetpack Compose via AndroidView

```kotlin
@Composable
fun TerminalViewCompose(
    session: TerminalSession,
    client: TerminalViewClient,
    fontSize: Int = 14,
    modifier: Modifier = Modifier
) {
    val context = LocalContext.current

    AndroidView(
        factory = { ctx ->
            TerminalView(ctx, null).apply {
                setTerminalViewClient(client)
                setTextSize(fontSize)
                attachSession(session)
            }
        },
        update = { view ->
            // React to state changes
            if (view.mTermSession != session) {
                view.attachSession(session)
            }
        },
        modifier = modifier.fillMaxSize()
    )
}
```

### Performance con AndroidView

**Implicaciones de rendimiento:**

1. **Rendering:** `TerminalView` usa Canvas nativo, que es muy eficiente. No hay overhead significativo de Compose wrapping ya que el View dibuja directamente.

2. **Input:** Los eventos de teclado y touch llegan al View nativo sin pasar por Compose, manteniendo la latencia baja.

3. **Recomposition:** El bloque `update` solo se ejecuta cuando cambian los parametros de Compose, no en cada frame del terminal. El terminal sigue redibujandose independientemente via `invalidate()`.

4. **Memory:** Un solo View nativo consume menos memoria que una jerarquia Compose equivalente para rendering de texto masivo.

5. **Limitaciones:**
   - No se beneficia del sistema de animaciones de Compose
   - Theme de Compose no se propaga automaticamente al View
   - Accessibility bridge puede tener gaps

**Conclusion:** AndroidView wrapping `TerminalView` es una estrategia viable y recomendada para la fase inicial. El rendimiento es practicamente identico al View nativo.

---

## 4. Kotlin Multiplatform para Terminal Core

### Viabilidad

KMP permite compartir logica de negocio entre Android, iOS, desktop y web. Para un terminal app:

**Lo que SI se puede compartir (commonMain):**
- Parsing de secuencias de escape (state machine pura)
- Buffer management (TerminalBuffer, TerminalRow)
- Color schemes y text styles
- Key mapping logic
- Session management state
- Configuracion y preferencias

**Lo que NO se puede compartir directamente:**
- PTY creation (syscalls nativos, diferentes en cada OS)
- Rendering (Canvas Android, Metal iOS, OpenGL desktop)
- UI (Compose Android, SwiftUI iOS)
- Clipboard access
- Filesystem bootstrap

### Arquitectura KMP Propuesta

```
commonMain/
    terminal/
        emulator/
            TerminalEmulator.kt       // State machine pura
            TerminalBuffer.kt         // Buffer management
            EscapeSequenceParser.kt   // Parser
        model/
            TextStyle.kt
            ColorScheme.kt
            TerminalState.kt
        session/
            SessionManager.kt         // Estado de sesiones

androidMain/
    pty/
        AndroidPtyManager.kt          // JNI a libc (forkpty, etc)
    rendering/
        CanvasTerminalRenderer.kt
    platform/
        AndroidClipboard.kt

iosMain/
    pty/
        IosPtyManager.kt              // Darwin PTY via expect/actual
    rendering/
        MetalTerminalRenderer.kt
    platform/
        IosClipboard.kt
```

### Rust via expect/actual o JNI

Para un futuro emulador Rust de alto rendimiento:

**Opcion A: JNI directo (Android)**
```kotlin
// androidMain
actual class RustTerminalEmulator {
    private external fun nativeCreate(): Long
    private external fun nativeProcess(handle: Long, data: ByteArray)
    // ...
    companion object {
        init { System.loadLibrary("terminal_rust") }
    }
}
```

**Opcion B: UniFFI (recomendado)**
UniFFI de Mozilla genera bindings automaticos Kotlin/Swift desde Rust. Se integra con KMP via expect/actual:

```kotlin
// commonMain
expect class NativeTerminalEngine {
    fun processInput(data: ByteArray)
    fun getScreenContent(): ScreenSnapshot
}

// androidMain (generated by UniFFI)
actual class NativeTerminalEngine {
    // Auto-generated JNI bindings
}

// iosMain (generated by UniFFI)
actual class NativeTerminalEngine {
    // Auto-generated Swift bindings
}
```

### Estado del Ecosistema KMP Terminal

- **BossTerm** (kshivang/BossTerm): Pure Kotlin terminal emulator con SSH/PTY para Compose Desktop. No es KMP completo pero demuestra viabilidad.
- **JediTerm** (JetBrains): Pure Java, usado en IntelliJ. Potencialmente portable a KMP pero pesado en dependencias Swing.
- **Termora**: Kotlin/JVM terminal con SSH. No KMP.

**Conclusion:** No existe un terminal engine KMP production-ready. La estrategia mas practica es empezar con Termux (Java) y portar gradualmente el parser a Kotlin common.

---

## 5. Plugin Architecture

### Opcion A: WASM Plugins (como Zellij)

**Como funciona Zellij:**
- Plugins escritos en cualquier lenguaje que compile a WASM (Rust, Go, C)
- Ejecutados en sandbox via `wasmi` (interprete WASM)
- Comunicacion host-plugin via Protocol Buffers
- Dos tipos: Pane plugins (con UI) y Background plugins (sin UI)
- Los plugins pueden renderizar UI en un panel del terminal y responder a eventos

**Viabilidad en Android:**
- `wasmi` o `wasmtime` pueden compilarse para Android via NDK
- Overhead de WASM en mobile: ~2-5x mas lento que nativo, aceptable para plugins no-criticos
- Sandboxing es un beneficio enorme en mobile (seguridad)
- Peso: El runtime WASM agrega ~2-5MB al APK

**Implementacion:**
```kotlin
interface WasmPluginHost {
    fun loadPlugin(wasmBytes: ByteArray): WasmPlugin
    fun unloadPlugin(id: String)
}

interface WasmPlugin {
    val id: String
    val name: String
    fun onEvent(event: TerminalEvent): PluginResponse
    fun render(): TerminalContent?  // null for background plugins
}
```

### Opcion B: Lua Scripting (como WezTerm)

**Como funciona WezTerm:**
- Configuracion completa en Lua 5.4
- Plugins distribuidos via Git URLs
- Hot-reload de configuracion
- Event system: `wezterm.on(name, callback)` / `wezterm.emit()`
- ~50 funciones exportadas al contexto Lua
- Conversion bidireccional de tipos Lua <-> Rust via `mlua` crate
- Plugins exponen `apply_to_config(config)` como entry point

**Viabilidad en Android:**
- LuaJIT o LuaJ (Java) disponibles para Android
- Muy liviano (~200KB para el interprete)
- Facil de aprender para usuarios
- Menor overhead que WASM
- Desventaja: Lua es single-threaded, no ideal para operaciones async pesadas

```kotlin
interface LuaScriptHost {
    fun loadScript(path: String)
    fun callFunction(name: String, vararg args: Any): Any?
    fun registerCallback(event: String, handler: (LuaTable) -> Unit)
    fun reloadConfig()
}
```

### Opcion C: Android Intents (como Termux)

**Como funciona Termux:**
- `termux-api` expone funcionalidades via Intents
- Apps externas invocan comandos via `am startservice`
- Plugins son APKs separados: termux-api, termux-float, termux-styling, termux-widget
- Comunicacion via ContentProviders y BroadcastReceivers
- Cada plugin es una app independiente con su propio proceso

**Ventajas:**
- Modelo ya probado y funcional
- Cada plugin se actualiza independientemente
- Aislamiento de procesos nativo de Android
- No requiere runtime extra

**Desventajas:**
- Latencia alta (IPC entre procesos)
- UX fragmentada (multiples APKs)
- Difusion en Play Store complicada
- No funciona en sandbox estricto (Android 14+)

### Opcion D: MCP Servers como Extension Points

**Estado actual de MCP (2025-2026):**
- MCP Apps es la primera extension oficial del protocolo
- Permite servidores MCP entregar UIs interactivas al host
- URI scheme `ui://` para declarar recursos UI
- Comunicacion bidireccional via JSON-RPC
- Sandboxed rendering en iframes (web) o WebView (mobile)

**Para un terminal app:**
```kotlin
interface MCPExtensionManager {
    suspend fun discoverServers(): List<MCPServerInfo>
    suspend fun connect(server: MCPServerInfo): MCPConnection
    suspend fun getTools(connection: MCPConnection): List<MCPTool>
    suspend fun callTool(
        connection: MCPConnection,
        tool: String,
        args: Map<String, Any>
    ): MCPResult
}
```

**Casos de uso:**
- AI assistant como MCP server (tools: explain_command, suggest_fix, complete_code)
- Git integration como MCP server (tools: git_status, git_diff, git_commit)
- Cloud deployment como MCP server (tools: deploy, check_status, view_logs)
- File browser como MCP server (resources: file://, directory://)

### Recomendacion: Enfoque Hibrido

1. **Fase 1:** Android Intents para compatibilidad con ecosistema Termux existente
2. **Fase 2:** MCP servers para integraciones AI y herramientas externas
3. **Fase 3:** Lua scripting para configuracion avanzada y automatizacion del usuario
4. **Fase 4:** WASM plugins para extensiones de terceros con sandboxing

---

## 6. Clean Architecture para Terminal App

### Mapeo a Capas

```
┌─────────────────────────────────────────────┐
│              PRESENTATION LAYER             │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │ Compose UI                          │    │
│  │  - TerminalScreen                   │    │
│  │  - SessionTabs                      │    │
│  │  - ExtraKeysBar                     │    │
│  │  - SettingsScreen                   │    │
│  │  - AIAssistantPanel                 │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │ ViewModels                          │    │
│  │  - TerminalViewModel               │    │
│  │  - SessionListViewModel            │    │
│  │  - SettingsViewModel               │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │ Rendering                           │    │
│  │  - TerminalRenderer (Canvas/GPU)    │    │
│  │  - TerminalView (AndroidView wrap)  │    │
│  └─────────────────────────────────────┘    │
├─────────────────────────────────────────────┤
│                DOMAIN LAYER                 │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │ Entities                            │    │
│  │  - TerminalState                    │    │
│  │  - Session                          │    │
│  │  - ColorScheme                      │    │
│  │  - KeyBinding                       │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │ Use Cases                           │    │
│  │  - CreateSessionUseCase             │    │
│  │  - SendInputUseCase                 │    │
│  │  - ResizeTerminalUseCase            │    │
│  │  - ManagePackagesUseCase            │    │
│  │  - AIAssistUseCase                  │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │ Repository Interfaces               │    │
│  │  - SessionRepository               │    │
│  │  - SettingsRepository              │    │
│  │  - PackageRepository               │    │
│  └─────────────────────────────────────┘    │
├─────────────────────────────────────────────┤
│                 DATA LAYER                  │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │ PTY I/O                             │    │
│  │  - PtyManager (JNI / Rust)          │    │
│  │  - ByteQueue (buffering)            │    │
│  │  - I/O Threads                      │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │ Terminal Engine                      │    │
│  │  - TerminalEmulator (VT100 parser)  │    │
│  │  - TerminalBuffer (screen state)    │    │
│  │  - EscapeSequenceHandler            │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │ Filesystem / Bootstrap              │    │
│  │  - BootstrapInstaller               │    │
│  │  - PackageManagerImpl               │    │
│  │  - FilesystemProvider               │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │ Settings / Preferences              │    │
│  │  - DataStore / SharedPreferences    │    │
│  │  - ThemeRepository                  │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

### Particularidades de un Terminal App vs App Tipica

| Aspecto | App tipica | Terminal App |
|---------|-----------|--------------|
| Data flow | Request-response | Streaming bidireccional continuo |
| State size | Modelos pequenos | Buffer de miles de lineas |
| Render frequency | On-demand | 60fps continuo durante output |
| Input model | Discrete events | Key-by-key streaming |
| Latency requirement | ~100ms ok | <16ms critico |
| Lifecycle | Standard Android | Sesiones que sobreviven la Activity |

**Implicacion:** Los Use Cases en un terminal app son mas simples que en una app tipica (no hay logica de negocio compleja), pero el Data Layer es mucho mas exigente en rendimiento. El patron Repository clasico aplica menos porque el "data" es un stream continuo de bytes, no entidades de BD.

### Dependency Injection

**Koin (recomendado para KMP y simplicidad):**
```kotlin
val terminalModule = module {
    // Engine
    single<TerminalEngine> { TermuxTerminalEngine() }

    // PTY
    single<PtyManager> { TermuxPtyManager() }

    // Renderer
    factory<TerminalRenderer> { CanvasTerminalRenderer() }

    // Session management
    single { SessionManager(get(), get()) }

    // AI
    single<AIProvider> { CloudAIProvider(get()) }

    // ViewModels
    viewModel { TerminalViewModel(get(), get()) }
}
```

Para intercambiar implementaciones (ej: cambiar Canvas por GPU renderer):
```kotlin
val gpuRenderModule = module {
    factory<TerminalRenderer> { OpenGLTerminalRenderer() }
}

// Override en test
val testModule = module {
    single<TerminalEngine> { FakeTerminalEngine() }
}
```

---

## 7. Migration Path

### Fase 0: Preparacion (1-2 semanas)

```
termuxapp/
├── app/                          # Termux app actual
├── terminal-emulator/            # YA existe como modulo
├── terminal-view/                # YA existe como modulo
├── termux-shared/                # YA existe como modulo
```

- Estudiar interfaces existentes (`TerminalSessionClient`, `TerminalViewClient`)
- Documentar todos los puntos de contacto entre modulos
- Setup proyecto nuevo con Gradle multi-module

### Fase 1: Wrap & Build (2-4 semanas)

```
newterm/
├── app/                          # Nueva app entry point (Compose)
├── core/
│   ├── terminal-engine/          # Interface + TermuxAdapter wrapper
│   ├── pty/                      # Interface + Termux JNI wrapper
│   ├── model/                    # Shared data classes
│   ├── common/                   # Utilities
│   └── designsystem/            # Theme, colors, typography
├── feature/
│   ├── terminal/                 # Terminal screen (AndroidView wrap)
│   ├── sessions/                 # Session management UI
│   └── settings/                 # Settings UI
├── libs/
│   ├── terminal-emulator/        # Termux module (as-is, git submodule)
│   └── terminal-view/            # Termux module (as-is, git submodule)
```

**Acciones concretas:**
1. Crear interfaces Kotlin (`TerminalEngine`, `PtyManager`, `TerminalRenderer`)
2. Implementar adapters sobre clases de Termux
3. Crear UI basica con Compose, usando `AndroidView` para wrapping de `TerminalView`
4. Inyectar dependencias con Koin
5. Verificar que funciona identico a Termux

### Fase 2: Compose UI (4-8 semanas)

- Construir UI completa en Compose:
  - Session tabs con drag-and-drop
  - Extra keys bar personalizable
  - Settings con Material 3
  - Split panes
- El `TerminalView` sigue siendo AndroidView wrapped
- Agregar features nuevas que Termux no tiene (temas, font picker, etc.)

### Fase 3: Renderer Upgrade (4-6 semanas)

- Implementar `OpenGLTerminalRenderer` o `VulkanTerminalRenderer`
- Mantener `CanvasTerminalRenderer` como fallback
- A/B testing de rendimiento
- Solo cambiar la implementacion inyectada en DI, sin tocar UI

### Fase 4: AI Integration (2-4 semanas)

- Agregar modulo `feature:ai-assistant`
- Implementar `MCPClient` para comunicacion con servidores MCP
- Panel de AI en la UI (inline suggestions, command explanation)
- Modulo completamente independiente, desactivable

### Fase 5: KMP Core (8-12 semanas, opcional)

- Portar `TerminalEmulator` parser a Kotlin common
- Mover `TerminalBuffer`, `TextStyle`, `ColorScheme` a commonMain
- Crear `expect/actual` para PTY (Android: JNI, iOS: Darwin)
- Habilitar target iOS

### Fase 6: Rust Engine (12-16 semanas, opcional)

- Compilar `alacritty_terminal` o `vte` para Android ARM64
- Crear bindings JNI via UniFFI
- Implementar `RustTerminalEngine` que cumple interfaz `TerminalEngine`
- Swap via DI, sin cambiar nada mas
- Benchmark vs Java engine

---

## 8. Real-World Modular Android Apps

### Now in Android (Google)

**Estructura:**
```
app/
core/
    core:data          # Repositories
    core:network       # Retrofit HTTP
    core:database      # Room local storage
    core:model         # Data classes
    core:designsystem  # Material 3 components
    core:ui            # Composite UI components
    core:datastore     # Preferences
    core:testing       # Test fakes
feature/
    feature:topic:api   # Navigation keys
    feature:topic:impl  # UI + ViewModel
    feature:foryou:api
    feature:foryou:impl
sync/                   # Background sync
```

**Patrones clave:**
- Feature modules divididos en `api` (navegacion) e `impl` (logica)
- Core modules nunca dependen de feature modules
- Comunicacion entre features via navigation APIs
- Pasar IDs primitivos, no objetos, entre features
- Convention plugins para build logic compartida
- Hilt para DI across modules

### Patrones Generales de Apps Grandes

**Tipos de modulo (Google official):**
1. **App module** - Entry point, depende de features
2. **Feature modules** - Una pantalla/flujo
3. **Data modules** - Repository + datasources para un dominio
4. **Common/Core modules** - Shared (UI, network, analytics, utils)
5. **Test modules** - Shared test utilities

**Dependency Inversion Pattern:**
```
database:api/          # Interface
database:impl:room/    # Produccion
database:impl:mock/    # Tests

// En build.gradle del app:
releaseImplementation(project(":database:impl:room"))
debugImplementation(project(":database:impl:mock"))
```

### Multi-Module Build Implications

**Build time:**
- Mas modulos = mas paralelismo en compilacion
- Cambio en 1 modulo solo recompila ese modulo + dependientes
- Convention plugins evitan duplicar configuracion
- Version catalogs centralizan dependencias

**Gradle tips:**
- Usar `implementation` (no `api`) para minimizar recompilacion transitiva
- Preferir modulos Kotlin puros sobre Android modules cuando no se necesitan recursos Android
- Configuration cache + build cache aceleran builds incrementales
- En Termux/Android: `NODE_OPTIONS="--max-old-space-size=4096"` para Gradle daemon

**Estado compartido entre modulos:**
- No compartir estado mutable directamente
- Usar repositories como single source of truth
- StateFlow/SharedFlow para estado reactivo
- Room/DataStore para persistencia cross-module
- Hilt/Koin scopes para lifecycle management

---

## Fuentes

- [Guide to Android app modularization](https://developer.android.com/topic/modularization)
- [Common modularization patterns](https://developer.android.com/topic/modularization/patterns)
- [Now in Android - GitHub](https://github.com/android/nowinandroid)
- [Zellij Plugin System](https://zellij.dev/documentation/plugins.html)
- [Zellij WASM Plugin Architecture](https://zellij.dev/news/new-plugin-system/)
- [WezTerm Plugin System](https://wezterm.org/config/plugins.html)
- [WezTerm Lua Configuration](https://wezterm.org/config/lua/general.html)
- [Alacritty VTE Parser](https://github.com/alacritty/vte)
- [alacritty_terminal crate](https://crates.io/crates/alacritty_terminal)
- [JediTerm - JetBrains](https://github.com/JetBrains/jediterm)
- [BossTerm - Kotlin Terminal](https://github.com/kshivang/BossTerm)
- [Termora - Kotlin/JVM Terminal](https://github.com/TermoraDev/termora)
- [MCP Apps Extension](https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/)
- [Hilt in multi-module apps](https://developer.android.com/training/dependency-injection/hilt-multi-module)
- [Using Views in Compose](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose)
- [Rust JNI Integration](https://medium.com/@antonio.dias.bastiao/rust-library-structure-for-android-a-deep-dive-into-jni-integration-854e7fdff6cb)
- [Developing Plugins for Zellij Guide](https://dasroot.net/posts/2026/03/developing-plugins-for-zellij-comprehensive-guide/)
