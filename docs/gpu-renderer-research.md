# GPU-Accelerated Terminal Renderer on Android: OpenGL ES 3.0

## Research Document - Production Architecture

---

## Table of Contents

1. [Texture Atlas for Glyphs](#1-texture-atlas-for-glyphs)
2. [Instanced Rendering for Text](#2-instanced-rendering-for-text)
3. [Damage Tracking / Dirty Regions](#3-damage-tracking--dirty-regions)
4. [Color Management](#4-color-management)
5. [SurfaceView Integration on Android](#5-surfaceview-integration-on-android)
6. [Font Rasterization Pipeline](#6-font-rasterization-pipeline)
7. [Performance Targets](#7-performance-targets)

---

## 1. Texture Atlas for Glyphs

### 1.1 Optimal Atlas Size for Mobile

**Recommendation: Start with 1024x1024, grow dynamically to 2048x2048 max.**

| Size | Memory (RGBA) | Memory (R8) | Use Case |
|------|--------------|-------------|----------|
| 512x512 | 1 MB | 256 KB | Too small, frequent overflow |
| 1024x1024 | 4 MB | 1 MB | Good initial size for mobile |
| 2048x2048 | 16 MB | 4 MB | Maximum practical on mobile |
| 4096x4096 | 64 MB | 16 MB | Max HW limit, too large for mobile |

Context from real implementations:

- **Android's own font renderer** (libhwui) uses multiple atlases of different sizes: alpha caches at 1024x512 (always allocated), 2048x256 (two instances), and 2048x512; RGBA caches at 1024x512 and 2048x256. These are allocated as needed. Source: Romain Guy's description of Android's font renderer.
- **Maximum texture size on OpenGL ES 3.0**: Guaranteed minimum is 2048x2048, virtually all modern Android GPUs (Adreno, Mali, PowerVR) support 4096x4096, but using that much is wasteful for a terminal.
- **Memory bandwidth**: Samsung recommends keeping average texture memory read bandwidth under 1 GBps with peaks under 3 GBps.

**Strategy for the terminal renderer:**

```
Initial allocation:
  - Grayscale atlas (R8):   1024x1024 = 1 MB  (monochrome glyphs)
  - Color atlas (RGBA8):     512x512  = 1 MB  (emoji, color glyphs)

Growth policy:
  - When atlas is >85% full, allocate a new page at same size
  - Maximum 4 atlas pages per type (4 MB grayscale, 4 MB color)
  - Total GPU memory for atlases: ~8 MB worst case
```

### 1.2 Atlas Packing Algorithms

Three main algorithms exist, with clear tradeoffs:

#### Shelf Packing (Recommended for terminals)

Divides the atlas into horizontal rows ("shelves"). Each shelf has a fixed height determined by the tallest glyph placed in it. New glyphs are placed left-to-right within a shelf. When a shelf is full, a new shelf is started below.

```
+------------------------------------------+
| A  B  C  D  E  F  G  H  [free]          | <- Shelf 0 (h=16)
+------------------------------------------+
| I  J  K  L  M  [free]                   | <- Shelf 1 (h=14)
+------------------------------------------+
| emoji1   emoji2   [free]                 | <- Shelf 2 (h=32)
+------------------------------------------+
|                                          |
|            [unallocated]                 |
|                                          |
+------------------------------------------+
```

**Advantages:**
- O(n) allocation where n = number of shelves (typically <50)
- Simple deallocation via reference counting per shelf
- Good fit for terminal glyphs (similar heights within a font)
- Used by Firefox/WebRender (`etagere` crate), proven at scale

**Disadvantages:**
- Wastes vertical space when glyph heights vary (emoji vs text)
- Solved by using separate atlases per glyph type

#### Skyline Packing

Maintains a "skyline" profile of the top edge of occupied space. Places new rectangles at the position that minimizes wasted space. O(N^2) where N is skyline points, but N is typically small.

**Better packing efficiency** than shelf, but more complex deallocation. Used in some game engines.

#### MaxRects

Maintains a list of maximal free rectangles. Best packing efficiency but O(n^2) for insertion with n free rects, and deallocation requires complex merging. Overkill for terminal use.

**Verdict from Firefox/WebRender research (etagere):** "The best compromise was the simple shelf allocator" due to balance of simplicity, packing efficiency, and performance. Their shelf allocator reduced glyph atlases from multiple textures to "rarely more than one or two textures."

### 1.3 When to Create New Atlas Pages

Triggers for new atlas page creation:

1. **No shelf fits the glyph width** and no vertical space remains for a new shelf
2. **Atlas utilization exceeds 85%** (proactive, avoids fragmentation pressure)
3. **New glyph type detected** (e.g., first emoji seen requires a color atlas page)

**Implementation approach:**

```java
class TextureAtlas {
    // Each atlas page is a GL texture
    List<AtlasPage> pages;

    AtlasRegion allocate(int width, int height) {
        // Try existing pages first
        for (AtlasPage page : pages) {
            AtlasRegion region = page.tryAllocate(width, height);
            if (region != null) return region;
        }
        // Create new page
        if (pages.size() < MAX_PAGES) {
            AtlasPage newPage = new AtlasPage(ATLAS_WIDTH, ATLAS_HEIGHT);
            pages.add(newPage);
            return newPage.tryAllocate(width, height);
        }
        // Trigger eviction on least-recently-used page
        return evictAndAllocate(width, height);
    }
}
```

### 1.4 How Alacritty Manages Its Atlas

Alacritty's rendering architecture (from `alacritty/src/renderer/`):

- **Dual backend**: `renderer::gles2::Renderer` for ES 2.0, `renderer::glsl3::Renderer` for modern GL
- **GlyphCache** (`renderer::GlyphCache`): Caches rasterized glyphs and maps them to atlas positions
- **Atlas structure**: Row-based packing (shelf algorithm). The atlas is a single GL texture; when full, a new texture is allocated
- **Rendering flow**:
  1. `Display.make_current()` activates GL context
  2. `RenderableContent` iterates over visible terminal cells
  3. For each glyph: look up in cache, rasterize if missing, upload to atlas via `glTexSubImage2D`
  4. `Renderer.draw_glyph()` adds instance data to batch
  5. Two draw calls: backgrounds (rects) + glyphs (textured quads)
  6. `Display.swap_buffers()`

A notable PR (#4373) proposes a "grid atlas" approach: a 256x256 grid of constant-size cells where each cell holds one glyph. A glyph's location is encoded as two 8-bit channels of an RGBA8 lookup texture. This makes rendering 1.5-2x faster on average and up to 20x in extreme cases.

### 1.5 How Warp Manages Its Atlas

From Warp's engineering blog:

- **Lazy cache fill**: Glyphs are rasterized and inserted into the atlas only when first needed during rendering, minimizing GPU memory consumption
- **Cache key**: Composite of font ID + glyph ID + font size + sub-pixel alignment offset
- **Sub-pixel alignment**: 3 sub-pixel offsets per glyph (balancing kerning accuracy vs memory)
- **Overflow strategy**: When an atlas texture fills up, Warp creates a new one (no eviction, just adds pages)
- **Packing**: Acknowledged as non-optimal; glyphs "could be packed more efficiently"
- **Backend**: Metal on macOS, wgpu for Linux/Windows/Web. Only 3 shader types needed: rectangles, images, glyphs (~200 lines of shader code each)
- **Performance**: >144fps on 4K monitors

### 1.6 How Contour Manages Separate Atlases

Contour uses three distinct atlas types:

1. **Monochrome atlas**: Standard text glyphs. Single-channel (R8) texture. Most frequently used.
2. **Color atlas**: Colored emoji and color fonts. RGBA8 texture. Loaded on demand.
3. **LCD anti-aliased atlas**: Sub-pixel rendered glyphs for LCD displays. RGB texture with 3x horizontal resolution. Not relevant for mobile (OLED screens, no sub-pixel geometry).

**Rendering pipeline:**
1. Text shaping produces glyphs with positions (HarfBuzz)
2. Each glyph's atlas ID + texture coordinate appended to coordinate array
3. Each glyph's screen position + color appended to vertex buffer
4. Buffers uploaded to GPU
5. Single draw command renders all text

**Segmentation**: Text runs are segmented by Unicode script property, emoji presentation style, and font style variants (bold, italic). Each segment is shaped individually with its own fallback font chain.

**Cache key**: Composed of the codepoint sequence of the "word" (delimited by spaces, gaps, SGR attribute changes) plus shared SGR attributes. This caches pre-shaped results at the word level.

### 1.7 Handling Nerd Font Glyphs

Nerd Font glyphs present specific challenges:

- **Variable widths**: Some glyphs are scaled to fit 1 cell, others naturally span ~1.6-1.8 cells wide
- **Nerd Font Mono**: Glyphs are forced into single-cell width, but may visually overflow
- **Nerd Font (non-mono)**: Symbols scaled down to max 2 cells wide, not scaled up

**Atlas strategy for Nerd Fonts:**

```
Standard glyph cell size: e.g., 10x20 pixels
Nerd Font icon in atlas:  may be 18x18 pixels (larger than cell width)

Solutions:
1. Clip to cell bounds during rendering (simplest, Alacritty approach)
2. Allow overflow into adjacent cell (Kitty approach for some glyphs)
3. Store at actual size in atlas, scale down via texture coordinates
   during rendering to fit cell (recommended)
```

**Known issues**: Underflow into previous cell is generally not handled. Microsoft Terminal has had multiple issues with Nerd Font wide glyph rendering (#14022, #17228, #11769).

**Recommended approach**: Store Nerd Font glyphs at their natural rasterized size in the atlas. During rendering, use the glyph's bearings and advance width to position it correctly within the cell(s) it occupies. If the glyph is wider than one cell, mark the next cell as a continuation (similar to CJK wide character handling).

### 1.8 Cache Eviction Strategies

**LRU (Least Recently Used) - Recommended:**

Used by `rusttype::gpu_cache`, `glyphon`, and Android's libhwui. Each glyph entry has a "last used frame" timestamp. When the atlas is full and a new glyph is needed:

1. Find the glyph (or shelf/region) with the oldest "last used" timestamp
2. Mark that region as free
3. Upload the new glyph into the freed space
4. Update the lookup cache

**For terminal emulators specifically:**

The working set of glyphs is typically small (ASCII printable = 95 chars x font variants). Eviction is rare unless:
- Multiple fonts are used (Nerd Fonts + regular + emoji)
- CJK text with thousands of unique characters
- Rapidly changing emoji content

**Practical approach:**

```
// Per-glyph metadata in the cache
struct CachedGlyph {
    int atlasPage;
    int x, y, w, h;         // Position in atlas
    int bearingX, bearingY;  // Font metrics
    int advanceX;
    long lastUsedFrame;      // For LRU eviction
}

// On atlas full:
// 1. Sort all cached glyphs by lastUsedFrame
// 2. Evict oldest 25% of glyphs
// 3. Rebuild free space tracking
// 4. This "generational" approach avoids per-glyph eviction overhead
```

**Warp's approach** is simpler: never evict, just add new atlas pages. This trades memory for simplicity. Acceptable on desktop, potentially problematic on mobile with constrained memory.

**Kitty's approach**: 3D texture array where each layer is a grid of fixed-size cells. The `sprite_idx` in GPUCell directly indexes into this array. Sprite positions are cached in a hash table mapping glyph identifiers to atlas coordinates.

---

## 2. Instanced Rendering for Text

### 2.1 Vertex Buffer Layout for Character Quads

A single quad (2 triangles, 6 vertices or 4 vertices with index buffer) serves as the base geometry for all glyphs. Per-instance data provides position, atlas coordinates, and colors.

**Base quad vertices (shared across all instances):**

```glsl
// 4 vertices forming a unit quad [0,0] to [1,1]
// Used with an index buffer: [0,1,2, 0,2,3]
const vec2 quadVertices[4] = vec2[](
    vec2(0.0, 0.0),  // bottom-left
    vec2(1.0, 0.0),  // bottom-right
    vec2(1.0, 1.0),  // top-right
    vec2(0.0, 1.0)   // top-left
);
```

**Or without index buffer (6 vertices, 2 triangles):**

```glsl
const vec2 quadVertices[6] = vec2[](
    vec2(0.0, 0.0), vec2(1.0, 0.0), vec2(1.0, 1.0),
    vec2(0.0, 0.0), vec2(1.0, 1.0), vec2(0.0, 1.0)
);
```

### 2.2 Instance Data Structure

**Per-glyph instance data (32 bytes per glyph, following Ghostty's model):**

```glsl
#version 300 es
precision highp float;

// Per-vertex (shared quad, divisor=0)
layout(location = 0) in vec2 a_quadVertex;

// Per-instance (divisor=1)
layout(location = 1) in vec2  a_gridPos;      // Terminal cell col, row
layout(location = 2) in vec4  a_glyphBounds;  // Atlas: x, y, w, h (texels)
layout(location = 3) in vec2  a_bearings;     // Glyph bearing X, Y
layout(location = 4) in vec4  a_fgColor;      // RGBA foreground
layout(location = 5) in uint  a_flags;        // Bold, italic, underline, etc.

uniform vec2 u_cellSize;       // Cell width, height in pixels
uniform vec2 u_atlasSize;      // Atlas texture dimensions
uniform vec2 u_screenSize;     // Viewport dimensions
uniform mat4 u_projection;     // Orthographic projection

out vec2 v_texCoord;
out vec4 v_color;
flat out uint v_flags;

void main() {
    // Glyph size from atlas bounds
    vec2 glyphSize = a_glyphBounds.zw;

    // Position within the cell using bearing offsets
    vec2 cellOrigin = a_gridPos * u_cellSize;
    vec2 glyphOffset = vec2(a_bearings.x, u_cellSize.y - a_bearings.y);
    vec2 pos = cellOrigin + glyphOffset + a_quadVertex * glyphSize;

    gl_Position = u_projection * vec4(pos, 0.0, 1.0);

    // Texture coordinates from atlas position
    vec2 atlasPos = a_glyphBounds.xy;
    v_texCoord = (atlasPos + a_quadVertex * glyphSize) / u_atlasSize;

    v_color = a_fgColor;
    v_flags = a_flags;
}
```

**Fragment shader for glyph rendering:**

```glsl
#version 300 es
precision highp float;

in vec2 v_texCoord;
in vec4 v_color;
flat in uint v_flags;

uniform sampler2D u_atlasGrayscale;
uniform sampler2D u_atlasColor;

out vec4 fragColor;

void main() {
    // Check if this is a color glyph (emoji)
    bool isColor = (v_flags & 0x01u) != 0u;

    if (isColor) {
        fragColor = texture(u_atlasColor, v_texCoord);
    } else {
        // Monochrome glyph: use alpha from atlas, color from instance
        float alpha = texture(u_atlasGrayscale, v_texCoord).r;
        fragColor = vec4(v_color.rgb, v_color.a * alpha);
    }
}
```

### 2.3 CPU-Side Buffer Setup (Java/JNI)

```java
// Buffer layout for instanced glyph rendering
// Each instance = 32 bytes
// Total buffer = numVisibleGlyphs * 32 bytes
// For 200 cols x 50 rows = 10,000 glyphs = 320 KB (fits easily in GPU)

int INSTANCE_STRIDE = 32; // bytes per instance

// Attribute setup with divisors
void setupInstancedAttributes(int vao, int instanceVBO) {
    glBindVertexArray(vao);
    glBindBuffer(GL_ARRAY_BUFFER, instanceVBO);

    // gridPos (vec2) - offset 0, size 8
    glEnableVertexAttribArray(1);
    glVertexAttribPointer(1, 2, GL_FLOAT, false, INSTANCE_STRIDE, 0);
    glVertexAttribDivisor(1, 1);  // Advance per instance

    // glyphBounds (vec4) - offset 8, size 16
    glEnableVertexAttribArray(2);
    glVertexAttribPointer(2, 4, GL_FLOAT, false, INSTANCE_STRIDE, 8);
    glVertexAttribDivisor(2, 1);

    // bearings (vec2) - offset 24, size 8 (packed as shorts)
    glEnableVertexAttribArray(3);
    glVertexAttribPointer(3, 2, GL_SHORT, false, INSTANCE_STRIDE, 24);
    glVertexAttribDivisor(3, 1);

    // fgColor (vec4) - offset 28, size 4 (packed as RGBA8)
    glEnableVertexAttribArray(4);
    glVertexAttribPointer(4, 4, GL_UNSIGNED_BYTE, true, INSTANCE_STRIDE, 28);
    glVertexAttribDivisor(4, 1);

    glBindVertexArray(0);
}
```

### 2.4 Achieving 2 Draw Calls Per Frame

The key insight shared by Alacritty, Ghostty, and Warp: a terminal frame can be rendered with just 2-3 draw calls:

**Draw Call 1: Backgrounds**
```
- Render colored rectangles for all cell backgrounds
- Include: cell backgrounds, selection highlights, cursor block
- Single instanced draw: glDrawArraysInstanced(GL_TRIANGLE_STRIP, 0, 4, numCells)
- Instance data: gridPos, bgColor, flags (selected, cursor, etc.)
```

**Draw Call 2: Glyphs**
```
- Render all text glyphs on top of backgrounds
- Single instanced draw: glDrawArraysInstanced(GL_TRIANGLE_STRIP, 0, 4, numGlyphs)
- Instance data: gridPos, atlasCoords, fgColor, flags
- Alpha blending enabled
```

**Optional Draw Call 3: Decorations**
```
- Underlines, strikethrough, cursor outline (beam/underline styles)
- Can be merged into Draw Call 1 as additional rect instances
```

**How Ghostty achieves this:**

Ghostty uses multiple sequential render passes but within a very tight pipeline:
1. `CellBg` pass: 4-byte RGBA per cell background
2. `CellText` pass: 32-byte instance per glyph with instanced rendering
3. Cursor pass: Cursor RGBA from uniforms
4. Custom shader pass (optional post-processing)

Each pass is a single draw call. The `Buffer<T>` generic type auto-grows and syncs efficiently. A semaphore-based swap chain with multiple frame states enables CPU to prepare frame N+1 while GPU renders frame N.

### 2.5 Batch Rendering of Colored Rectangles

**Background rectangle instance data:**

```glsl
// Per-instance for background pass
layout(location = 1) in vec2  a_gridPos;    // Cell column, row
layout(location = 2) in vec4  a_bgColor;    // Background RGBA
layout(location = 3) in uint  a_flags;      // Cursor, selected, wide char

uniform vec2 u_cellSize;
uniform mat4 u_projection;

void main() {
    vec2 size = u_cellSize;
    // Wide character flag: double the width
    if ((a_flags & 0x02u) != 0u) size.x *= 2.0;

    vec2 pos = a_gridPos * u_cellSize + a_quadVertex * size;
    gl_Position = u_projection * vec4(pos, 0.0, 1.0);
}
```

**Warp's approach to styled rectangles:** Uses distance fields for rounded corners, borders, and gradients all within the fragment shader. The key formula:

```metal
float distance_from_rect(vec2 pixel_pos, vec2 rect_center,
                         vec2 rect_corner, float corner_radius) {
    vec2 p = pixel_pos - rect_center;
    vec2 q = abs(p) - (rect_corner - corner_radius);
    return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - corner_radius;
}
```

Anti-aliasing via `smoothstep(-0.75, -0.1, distance)`.

---

## 3. Damage Tracking / Dirty Regions

### 3.1 How to Track Which Cells Changed

**Line-based damage tracking (Alacritty approach):**

```rust
// Conceptual structure
struct LineDamageBounds {
    line: usize,
    left: usize,   // Leftmost changed column
    right: usize,  // Rightmost changed column
}

struct FrameDamage {
    full: bool,                      // Full redraw needed
    lines: Vec<LineDamageBounds>,    // Per-line damage
    rects: Vec<Rect>,                // Additional damage rects (UI overlays)
}
```

Alacritty's `DamageTracker` maintains two `FrameDamage` structs (double-buffered) and tracks:
- Previous Vi cursor position
- Previous selection range
- Per-line column bounds of changes

When the cursor moves, both old and new positions are marked damaged. `swap_damage()` advances to the next frame and resets the active frame's damage state.

**Damage rect merging:**

```rust
fn merge_rects(lhs: Rect, rhs: Rect) -> Rect {
    let left_x = min(lhs.x, rhs.x);
    let right_x = max(lhs.x + lhs.width, rhs.x + rhs.width);
    let y_top = max(lhs.y + lhs.height, rhs.y + rhs.height);
    let y_bottom = min(lhs.y, rhs.y);
    Rect::new(left_x, y_bottom, right_x - left_x, y_top - y_bottom)
}
```

Overlapping rects are merged into bounding rects. Full-screen damage falls back to a single viewport-sized rect.

### 3.2 Partial Redraw Strategies

**Strategy 1: Scissor-based partial redraw**
```
1. Compute damage rects from changed cells
2. Set GL scissor rect to bounding box of damage
3. Clear only the scissored region
4. Render only cells within the damage region
5. Report damage to compositor (Wayland damage_buffer)
```

**Strategy 2: Full vertex buffer, selective upload**
```
1. Maintain a full-screen vertex/instance buffer
2. When cells change, update only the changed instances in the buffer
3. Use glBufferSubData() for partial buffer updates
4. Still issue full draw calls (GPU clips efficiently)
5. Saves CPU time on buffer construction
```

**Strategy 3: Ring buffer for scrolling**
```
1. Maintain vertex buffer as a ring buffer indexed by terminal line
2. On scroll: advance the ring buffer offset, only add new line's data
3. Avoids rebuilding the entire buffer on every scroll event
```

### 3.3 How Ghostty Does Dirty Tracking

Ghostty's approach (from source analysis):

- **Renderer state** guarded by `std.Thread.Mutex` on `renderer_state`
- **`updateFrame()` method**: Locks the mutex, reads terminal grid, cursor position, selection, builds vertex buffers. Locking is minimal and brief.
- **`drawFrame()` method**: Issues GPU commands without locking
- **Dirty notification**: Terminal state changes trigger renderer notifications via a mailbox pattern using `xev.Async` wakeups
- **Frame states**: Swap chain with multiple frame states (typically 2-3). Semaphore ensures CPU does not overwrite GPU-in-use buffers
- **Draw timer**: Fixed at 8ms for 120fps rendering target
- Ghostty always redraws the full framebuffer on any change. The author acknowledges this wastes energy but states "it's not a performance bottleneck." Damage tracking in Ghostty is primarily about reporting damage regions to the display server (Wayland), not about skipping GPU work.

### 3.4 How Rio's Redux State Machine Works

Rio's Sugarloaf renderer uses a Redux-inspired pattern:

```
State Machine Flow:
1. Terminal output produces "actions" (cell changes, cursor moves, scrolls)
2. Actions dispatched to a "reducer" that updates terminal state
3. Reducer marks which lines have changed (dirty flags)
4. Renderer reads dirty flags before each frame
5. Only lines with dirty=true have their vertex data regenerated
6. Unchanged lines reuse previously uploaded GPU buffers
7. After rendering, dirty flags are cleared

Benefits:
- Clear separation of state mutation from rendering
- Predictable, unidirectional data flow
- Easy to reason about what changed and why
- Natural batching: multiple rapid state changes
  collapse into a single dirty flag per line
```

Sugarloaf supports DX11, DX12, Metal, Vulkan, GLES3, Angle, and WebGPU through wgpu, giving it the broadest backend coverage of any terminal renderer.

### 3.5 Scrolling Optimization

**Option A: Texture scroll (blit copy)**
```
On scroll by N lines:
1. glBlitFramebuffer() to copy existing content shifted by N*cellHeight pixels
2. Only render the N new lines that scrolled into view
3. Very fast for small scrolls (1-3 lines)
4. Requires an intermediate framebuffer
```

**Option B: Ring buffer approach**
```
On scroll:
1. Advance a line offset counter (modulo total visible lines)
2. Update only the new line's instance data
3. Vertex shader adds the offset to grid positions
4. No data copying, no GPU-GPU transfer
5. Best for continuous scrolling (e.g., large output)
```

**Option C: Full redraw (simplest)**
```
On any scroll:
1. Rebuild entire instance buffer from terminal state
2. Issue normal draw calls
3. Modern GPUs handle this in <2ms for typical terminal sizes
4. Used by Ghostty without performance issues
```

**Kitty's pixel-level scrolling** (v0.46+): Instead of jumping line-by-line, scrolling moves at the pixel level. This requires sub-line rendering offsets but provides a smooth visual experience.

**Recommendation for Android**: Start with Option C (full redraw). If profiling shows scrolling as a bottleneck (unlikely at terminal sizes), implement Option B. Option A adds complexity with marginal benefit.

---

## 4. Color Management

### 4.1 True Color (24-bit) Support

Terminal cells can specify colors in several formats:

```
SGR 38;2;R;G;B  -> Foreground: 24-bit RGB
SGR 48;2;R;G;B  -> Background: 24-bit RGB
SGR 38;5;N      -> Foreground: 256-color palette index
SGR 48;5;N      -> Background: 256-color palette index
SGR 30-37       -> Foreground: 8 basic ANSI colors
SGR 40-47       -> Background: 8 basic ANSI colors
SGR 90-97       -> Foreground: 8 bright ANSI colors
SGR 100-107     -> Background: 8 bright ANSI colors
```

**Color storage in instance data:**

Pack as RGBA8 (4 bytes). The 256-color palette and ANSI colors are resolved to RGB on the CPU before uploading to the GPU. No need for palette lookup in shaders.

```java
// Resolve color to RGBA8
int resolveColor(TerminalCell cell, boolean foreground) {
    int colorType = foreground ? cell.fgColorType : cell.bgColorType;
    switch (colorType) {
        case COLOR_DEFAULT:
            return foreground ? defaultFgColor : defaultBgColor;
        case COLOR_INDEXED_256:
            return palette256[cell.colorIndex];
        case COLOR_RGB:
            return cell.colorRGB | 0xFF000000; // Add full alpha
    }
}
```

### 4.2 256 Color Palette

Standard 256-color palette structure:

```
Colors 0-7:     Standard ANSI colors (configurable)
Colors 8-15:    Bright ANSI colors (configurable)
Colors 16-231:  6x6x6 color cube
                R = (index - 16) / 36 * 51
                G = ((index - 16) / 6 % 6) * 51
                B = ((index - 16) % 6) * 51
Colors 232-255: Grayscale ramp (24 shades)
                V = (index - 232) * 10 + 8
```

Store the entire palette as a 256-entry array of RGBA8 values, resolved at cell processing time.

### 4.3 Bold/Dim/Italic/Underline/Strikethrough Rendering

**Bold**: Two approaches:
1. Use a bold font variant (separate atlas entries with bold typeface)
2. Shift glyph position by +1 pixel and overdraw (fake bold, simpler)

**Dim**: Multiply foreground color alpha by 0.5 (or multiply RGB by 0.5)

**Italic**: Use italic font variant from the font family. If unavailable, apply a synthetic shear transform:

```glsl
// Synthetic italic via shear in vertex shader
if ((a_flags & FLAG_ITALIC) != 0u) {
    float shear = 0.2; // ~12 degree slant
    pos.x += (u_cellSize.y - (pos.y - cellOrigin.y)) * shear;
}
```

**Underline**: Render as a horizontal line at the font's underline position:

```glsl
// In the background/decoration pass
// Underline is a thin rectangle at underlineY
vec2 underlinePos = cellOrigin + vec2(0.0, underlineY);
vec2 underlineSize = vec2(u_cellSize.x, underlineThickness);
```

Underline styles: single, double, curly, dotted, dashed. Curly underlines require a sine wave in the fragment shader:

```glsl
// Curly underline in fragment shader
float wave = sin(pos.x * frequency) * amplitude;
float dist = abs(pos.y - (underlineY + wave));
float alpha = smoothstep(thickness, 0.0, dist);
```

**Strikethrough**: Same as underline but positioned at ~60% of cell height.

### 4.4 Cursor Rendering

**Block cursor**: A filled rectangle the size of one cell, rendered in the background pass with inverse colors (swap fg/bg of the cell under cursor).

**Beam cursor**: A thin vertical line (2-3 pixels wide) at the left edge of the cursor cell.

**Underline cursor**: A thin horizontal line at the bottom of the cursor cell.

**Blinking**: Toggle visibility using a timer. Ghostty uses a 500ms on/500ms off cycle. Implementation:

```java
// In the render loop
long now = System.nanoTime();
boolean cursorVisible = ((now / 500_000_000L) % 2) == 0;
// Only include cursor instance data when visible
```

### 4.5 Selection Highlight Rendering

Selection is rendered as a semi-transparent overlay in the background pass:

```glsl
// Selection highlight: blend with existing background
vec4 selectionColor = vec4(selectionRGB, 0.3); // 30% opacity overlay
// Or: invert the background color
vec4 selectionColor = vec4(1.0 - bgColor.rgb, 1.0);
```

Selection spans are computed on the CPU from start/end cell coordinates, handling:
- Rectangular selection (column-based)
- Line-based selection (full lines between start and end)
- Word/line double/triple-click selection

### 4.6 Wide Characters (CJK)

CJK characters occupy 2 cells. The instance data for a wide character:
- First cell: Contains the glyph instance with `width = 2 * cellSize.x`
- Second cell: Marked as "continuation" (no glyph rendered, but background is still drawn)

```java
if (cell.isWideChar()) {
    // Glyph width spans 2 cells
    instanceData.glyphBounds.z *= 2; // Or use actual glyph width
    // Next cell is a spacer, skip glyph rendering for it
    nextCell.flags |= FLAG_WIDE_CONTINUATION;
}
```

---

## 5. SurfaceView Integration on Android

### 5.1 EGLContext Setup for OpenGL ES 3.0

```java
public class TerminalRenderer {
    private EGLDisplay eglDisplay;
    private EGLContext eglContext;
    private EGLSurface eglSurface;

    void initEGL(Surface surface) {
        eglDisplay = EGL14.eglGetDisplay(EGL14.EGL_DEFAULT_DISPLAY);

        int[] version = new int[2];
        EGL14.eglInitialize(eglDisplay, version, 0, version, 1);

        // Request OpenGL ES 3.0 context
        int[] configAttribs = {
            EGL14.EGL_RENDERABLE_TYPE, EGLExt.EGL_OPENGL_ES3_BIT_KHR,
            EGL14.EGL_RED_SIZE, 8,
            EGL14.EGL_GREEN_SIZE, 8,
            EGL14.EGL_BLUE_SIZE, 8,
            EGL14.EGL_ALPHA_SIZE, 8,
            EGL14.EGL_DEPTH_SIZE, 0,      // No depth buffer needed
            EGL14.EGL_STENCIL_SIZE, 0,     // No stencil needed
            EGL14.EGL_NONE
        };

        EGLConfig[] configs = new EGLConfig[1];
        int[] numConfigs = new int[1];
        EGL14.eglChooseConfig(eglDisplay, configAttribs, 0,
                              configs, 0, 1, numConfigs, 0);

        int[] contextAttribs = {
            EGL14.EGL_CONTEXT_CLIENT_VERSION, 3,  // ES 3.0
            EGL14.EGL_NONE
        };

        eglContext = EGL14.eglCreateContext(eglDisplay, configs[0],
                                            EGL14.EGL_NO_CONTEXT,
                                            contextAttribs, 0);

        // Create window surface from Android Surface
        int[] surfaceAttribs = { EGL14.EGL_NONE };
        eglSurface = EGL14.eglCreateWindowSurface(eglDisplay, configs[0],
                                                   surface,
                                                   surfaceAttribs, 0);

        EGL14.eglMakeCurrent(eglDisplay, eglSurface, eglSurface, eglContext);
    }
}
```

### 5.2 Threading Model

**Critical rule**: GLES operations use thread-local storage, not passed arguments. The EGLContext must be "current" on exactly one thread at a time.

**Recommended architecture:**

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│  Main/UI    │     │  Render      │     │  Terminal     │
│  Thread     │     │  Thread      │     │  I/O Thread   │
│             │     │              │     │              │
│ - Touch     │     │ - EGL ctx    │     │ - PTY read   │
│   events    │────>│ - GL calls   │<────│ - ANSI parse │
│ - Layout    │     │ - Atlas mgmt │     │ - Grid update│
│ - Android   │     │ - Frame draw │     │ - Dirty mark │
│   lifecycle │     │ - Swap bufs  │     │              │
└─────────────┘     └──────────────┘     └──────────────┘
       │                    │                     │
       │   Choreographer    │    Mutex/Mailbox    │
       │   VSYNC callback   │    for grid state   │
       └────────────────────┘─────────────────────┘
```

**Implementation with HandlerThread:**

```java
public class RenderThread extends HandlerThread {
    private EGLContext eglContext;
    private EGLSurface eglSurface;
    private final Object stateLock = new Object();

    // Called on render thread
    void onSurfaceCreated(Surface surface) {
        initEGL(surface);
        initShaders();
        initBuffers();
        initAtlases();
    }

    // Called on render thread, triggered by Choreographer
    void onDrawFrame() {
        synchronized (stateLock) {
            updateInstanceBuffersFromTerminalState();
        }
        drawBackgrounds();
        drawGlyphs();
        drawCursor();
        EGL14.eglSwapBuffers(eglDisplay, eglSurface);
    }

    // Called from terminal I/O thread
    void notifyTerminalChanged() {
        // Post render request to render thread's handler
        handler.post(this::onDrawFrame);
    }
}
```

### 5.3 Handling Surface Lifecycle

**Critical lifecycle events:**

```java
// SurfaceHolder.Callback implementation
public void surfaceCreated(SurfaceHolder holder) {
    // Surface exists, safe to create EGLSurface
    renderThread.post(() -> initEGL(holder.getSurface()));
}

public void surfaceChanged(SurfaceHolder holder, int format,
                           int width, int height) {
    // Resize viewport and projection matrix
    renderThread.post(() -> {
        glViewport(0, 0, width, height);
        updateProjectionMatrix(width, height);
        recalculateGridDimensions(width, height);
    });
}

public void surfaceDestroyed(SurfaceHolder holder) {
    // MUST release EGLSurface before returning
    // Block until render thread completes cleanup
    renderThread.postAndWait(() -> {
        EGL14.eglMakeCurrent(eglDisplay, EGL14.EGL_NO_SURFACE,
                             EGL14.EGL_NO_SURFACE, EGL14.EGL_NO_CONTEXT);
        EGL14.eglDestroySurface(eglDisplay, eglSurface);
        eglSurface = null;
    });
}
```

**Key constraint**: `surfaceDestroyed` is called during configuration changes (rotation). You must release the EGLSurface synchronously before returning. The EGLContext can be preserved.

### 5.4 VSync and Frame Pacing

**Using Choreographer (recommended for terminal):**

```java
// Register for VSYNC callbacks
Choreographer.getInstance().postFrameCallback(new Choreographer.FrameCallback() {
    @Override
    public void doFrame(long frameTimeNanos) {
        if (isDirty) {
            renderThread.post(() -> onDrawFrame());
            isDirty = false;
        }
        // Re-register for next frame (only if needed)
        if (shouldRender) {
            Choreographer.getInstance().postFrameCallback(this);
        }
    }
});
```

**Android Frame Pacing library (Swappy) integration for advanced control:**

```cpp
// NDK integration
#include <swappy/swappyGL.h>

// Initialize
SwappyGL_init(env, activity);
SwappyGL_setSwapIntervalNS(SWAPPY_SWAP_120FPS); // 8.33ms

// In render loop (replace eglSwapBuffers)
SwappyGL_swap(eglDisplay, eglSurface);

// Swappy handles:
// - Presentation timestamps (EGL_ANDROID_presentation_time)
// - Sync fences (EGL_KHR_fence_sync) to prevent buffer-stuffing
// - Dynamic refresh rate selection (120/90/60 Hz)
```

**Frame pacing at 120Hz:** The Xiaomi 15T Pro supports 120Hz. At 120Hz, each frame has only 8.33ms. The Swappy library automatically selects appropriate rates:
- If rendering completes in <8.33ms: run at 120 FPS
- If rendering takes 8.33-11.11ms: drop to 90 FPS
- If rendering takes 11.11-16.67ms: drop to 60 FPS

### 5.5 Screen Rotation Without Losing State

```java
// Preserve EGLContext across rotation
public class TerminalGLSurfaceView extends GLSurfaceView {
    public TerminalGLSurfaceView(Context context) {
        super(context);
        setEGLContextClientVersion(3);
        setPreserveEGLContextOnPause(true);  // KEY: preserves GL state
        setRenderer(new TerminalRenderer());
        setRenderMode(RENDERMODE_WHEN_DIRTY);  // Only render on demand
    }
}
```

**Manual EGL approach (more control):**

```java
// On rotation:
// 1. EGLContext is preserved (never destroyed)
// 2. Old EGLSurface is destroyed (surface gone)
// 3. New Surface created by Android
// 4. New EGLSurface created from new Surface
// 5. EGLContext reattached to new EGLSurface
// 6. All GL resources (textures, VBOs, VAOs, shaders) survive
// 7. Only viewport and projection matrix need updating
// 8. Grid dimensions recalculated for new orientation

void onSurfaceRecreated(Surface newSurface) {
    // Destroy old surface binding
    EGL14.eglMakeCurrent(display, EGL_NO_SURFACE, EGL_NO_SURFACE, context);
    EGL14.eglDestroySurface(display, oldSurface);

    // Create new surface, reattach existing context
    eglSurface = EGL14.eglCreateWindowSurface(display, config,
                                               newSurface, attribs, 0);
    EGL14.eglMakeCurrent(display, eglSurface, eglSurface, eglContext);

    // Update viewport only
    glViewport(0, 0, newWidth, newHeight);
    updateProjectionMatrix(newWidth, newHeight);
}
```

### 5.6 120Hz Display Support

```java
// Request 120Hz refresh rate (Android 11+)
// Preferred: use Surface.setFrameRate()
surface.setFrameRate(120.0f, Surface.FRAME_RATE_COMPATIBILITY_DEFAULT);

// Alternative: set preferred display mode
Display display = getDisplay();
Display.Mode[] modes = display.getSupportedModes();
for (Display.Mode mode : modes) {
    if (mode.getRefreshRate() >= 119.0f) {
        WindowManager.LayoutParams params = getWindow().getAttributes();
        params.preferredDisplayModeId = mode.getModeId();
        getWindow().setAttributes(params);
        break;
    }
}

// Detect refresh rate changes
DisplayManager dm = getSystemService(DisplayManager.class);
dm.registerDisplayListener(new DisplayManager.DisplayListener() {
    @Override
    public void onDisplayChanged(int displayId) {
        float refreshRate = getDisplay().getRefreshRate();
        renderThread.updateFrameInterval(1_000_000_000L / (long) refreshRate);
    }
}, handler);
```

---

## 6. Font Rasterization Pipeline

### 6.1 FreeType for Glyph Rasterization

FreeType is the standard choice for Android (it's what Android uses internally via Skia). For a terminal renderer in Java/JNI:

```cpp
// JNI layer: FreeType initialization
FT_Library ftLibrary;
FT_Init_FreeType(&ftLibrary);

FT_Face face;
FT_New_Face(ftLibrary, fontPath, 0, &face);

// Set size for high-DPI (446 DPI on Xiaomi 15T Pro)
// For a 13pt font at 446 DPI:
// pixel_size = 13 * 446 / 72 = ~80 pixels
FT_Set_Char_Size(face, 0, 13 * 64, 446, 446);
// Or set pixel size directly:
FT_Set_Pixel_Sizes(face, 0, desiredPixelHeight);
```

**Alternative: HarfBuzz for text shaping** (needed for proper ligature and complex script support):

```cpp
hb_font_t* hbFont = hb_ft_font_create(face, NULL);
hb_buffer_t* buf = hb_buffer_create();
hb_buffer_add_utf8(buf, text, -1, 0, -1);
hb_buffer_set_direction(buf, HB_DIRECTION_LTR);
hb_shape(hbFont, buf, NULL, 0);

unsigned int glyphCount;
hb_glyph_info_t* glyphInfo = hb_buffer_get_glyph_infos(buf, &glyphCount);
hb_glyph_position_t* glyphPos = hb_buffer_get_glyph_positions(buf, &glyphCount);
```

### 6.2 Sub-Pixel Positioning

For proportional text (though terminals typically use monospace), sub-pixel positioning places glyphs at fractional pixel boundaries for proper kerning.

**For monospace terminal text**: Sub-pixel X positioning is generally not needed since all glyphs are placed on a fixed grid. However, Y positioning can improve baseline alignment.

**Warp's approach**: 3 sub-pixel offsets per glyph (0, 1/3, 2/3 pixel). Each offset generates a separate atlas entry. This triples the atlas memory usage per glyph but provides accurate positioning.

**Recommendation for terminal**: Skip sub-pixel X positioning for monospace fonts. Use integer pixel positions aligned to the cell grid. This simplifies the atlas (one entry per glyph per font variant) and avoids the memory multiplication.

### 6.3 Hinting on Mobile Screens

From FreeType's official recommendations:

**At 446 DPI (Xiaomi 15T Pro): Hinting is largely unnecessary.**

> "On high-resolution displays, the pixels are so small that the chance of being completely covered and therefore completely black is fairly good."

> "At resolutions in excess of 300 DPI, it is possible to forego font hinting entirely."

**Recommended configuration:**

```cpp
// For ~446 DPI screen:
// Use FT_LOAD_NO_HINTING or FT_LOAD_TARGET_LIGHT
FT_Load_Glyph(face, glyphIndex, FT_LOAD_TARGET_LIGHT | FT_LOAD_RENDER);

// FT_LOAD_TARGET_LIGHT: Slight hinting (vertical only)
// - Preserves inter-glyph spacing
// - Minimal grid-fitting artifacts
// - Good for any DPI above ~200

// At 446 DPI, you can even use:
FT_Load_Glyph(face, glyphIndex, FT_LOAD_NO_HINTING | FT_LOAD_RENDER);
// No hinting at all - glyphs render at their designed proportions
```

**Stem darkening**: Not needed at 446 DPI. Stem darkening emboldens glyphs at small sizes for readability on low-DPI screens. On high-DPI displays, stems are already multiple pixels wide.

**LCD sub-pixel rendering**: Not applicable on OLED screens. OLED pixels have different sub-pixel arrangements (PenTile on most Samsung-made AMOLEDs, which the Xiaomi 15T Pro likely uses). Use standard grayscale anti-aliasing instead.

### 6.4 DPI Handling

```java
// Get device DPI on Android
DisplayMetrics metrics = context.getResources().getDisplayMetrics();
float dpi = metrics.xdpi;  // Horizontal DPI
float density = metrics.density;  // Density multiplier (e.g., 3.0 for xxhdpi)

// Calculate pixel size for desired point size
int pointSize = 13;  // User-configurable
int pixelSize = Math.round(pointSize * dpi / 72.0f);

// Xiaomi 15T Pro: 2772x1280 on 6.83"
// Diagonal PPI: sqrt(2772^2 + 1280^2) / 6.83 ≈ 446 DPI
// 13pt at 446 DPI = ~80 pixels tall
```

### 6.5 Emoji Rendering (CBDT/CBLC)

Android uses NotoColorEmoji.ttf which stores emoji as CBDT/CBLC color bitmaps (PNG images embedded in the font).

**Detection:**

```cpp
bool isColorEmojiFont(FT_Face face) {
    static const uint32_t cbdtTag = FT_MAKE_TAG('C', 'B', 'D', 'T');
    unsigned long length = 0;
    FT_Load_Sfnt_Table(face, cbdtTag, 0, nullptr, &length);
    return (length > 0);
}
```

**Loading color glyphs:**

```cpp
void setupColorFont(FT_Face face, int pixelSize) {
    // Color emoji fonts have fixed sizes (bitmap strikes)
    // Select the closest matching size
    int bestMatch = 0;
    int bestDiff = INT_MAX;
    for (int i = 0; i < face->num_fixed_sizes; i++) {
        int diff = abs(pixelSize - face->available_sizes[i].width);
        if (diff < bestDiff) {
            bestDiff = diff;
            bestMatch = i;
        }
    }
    FT_Select_Size(face, bestMatch);
}

void rasterizeColorGlyph(FT_Face face, uint32_t codepoint) {
    uint32_t glyphIndex = FT_Get_Char_Index(face, codepoint);
    FT_Load_Glyph(face, glyphIndex, FT_LOAD_COLOR | FT_LOAD_RENDER);

    FT_GlyphSlot slot = face->glyph;
    // slot->bitmap.pixel_mode == FT_PIXEL_MODE_BGRA
    // slot->bitmap.buffer contains BGRA data
    // Convert to RGBA for OpenGL upload

    // Upload to COLOR atlas (RGBA8 texture)
    // Note: emoji may need scaling to fit cell dimensions
}
```

**BGRA to RGBA conversion:**

```cpp
void convertBGRAtoRGBA(uint8_t* src, uint8_t* dst,
                       int width, int height) {
    for (int i = 0; i < width * height; i++) {
        dst[i * 4 + 0] = src[i * 4 + 2]; // R <- B
        dst[i * 4 + 1] = src[i * 4 + 1]; // G <- G
        dst[i * 4 + 2] = src[i * 4 + 0]; // B <- R
        dst[i * 4 + 3] = src[i * 4 + 3]; // A <- A
    }
}
```

### 6.6 Fallback Fonts for Missing Glyphs

```
Font fallback chain for a terminal:
1. Primary font (user-selected, e.g., JetBrains Mono)
2. Nerd Font symbols (e.g., Symbols Nerd Font)
3. CJK font (e.g., Noto Sans CJK)
4. Emoji font (NotoColorEmoji.ttf)
5. System fallback (Roboto, DroidSans)
6. Last resort: render .notdef (empty box / tofu)

Implementation:
- Try FT_Get_Char_Index() on each font in order
- First font returning glyphIndex != 0 is used
- Cache the font->codepoint mapping to avoid repeated lookups
- Contour segments text runs by Unicode script property to
  use the appropriate font for each segment
```

---

## 7. Performance Targets

### 7.1 Frame Budget at 120Hz

```
Total frame time: 8.33ms

Budget breakdown:
├── Terminal state read + dirty check:  0.5ms
├── Instance buffer construction:       1.0ms
│   ├── Background instances:           0.3ms
│   └── Glyph instances:                0.7ms
├── Buffer upload (glBufferSubData):    0.5ms
├── Draw call 1 (backgrounds):         0.5ms
├── Draw call 2 (glyphs):              1.0ms
├── Decorations + cursor:              0.3ms
├── eglSwapBuffers:                    1.0ms
└── Overhead/margin:                   3.53ms
                                       ─────
Total GPU time target:                 4.8ms
Safety margin:                         3.53ms (42%)
```

**Typical terminal workload:**
- 80x24 grid = 1,920 cells = ~1,920 glyph instances + 1,920 background instances
- 200x50 grid = 10,000 cells = ~10,000 instances maximum
- Instance buffer size: 10,000 * 32 bytes = 320 KB (trivial for GPU)

### 7.2 Measuring Rendering Performance on Android

**Method 1: Frame time measurement**

```java
long frameStart = System.nanoTime();
drawFrame();
EGL14.eglSwapBuffers(display, surface);
long frameEnd = System.nanoTime();
float frameTimeMs = (frameEnd - frameStart) / 1_000_000f;
// Log if exceeds target: 8.33ms for 120Hz
if (frameTimeMs > 8.33f) {
    Log.w("Renderer", "Frame exceeded budget: " + frameTimeMs + "ms");
}
```

**Method 2: GL timestamp queries (GLES 3.0)**

```java
// More accurate GPU timing
int[] queryIds = new int[2];
GLES30.glGenQueries(2, queryIds, 0);

GLES30.glBeginQuery(GL_TIME_ELAPSED_EXT, queryIds[0]); // Extension check needed
drawBackgrounds();
GLES30.glEndQuery(GL_TIME_ELAPSED_EXT);

GLES30.glBeginQuery(GL_TIME_ELAPSED_EXT, queryIds[1]);
drawGlyphs();
GLES30.glEndQuery(GL_TIME_ELAPSED_EXT);

// Read results next frame (to avoid stall)
long[] gpuTimeNs = new long[1];
GLES30.glGetQueryObjectui64v(queryIds[0], GL_QUERY_RESULT, gpuTimeNs, 0);
```

**Method 3: Choreographer frame callback timing**

```java
Choreographer.getInstance().postFrameCallback(frameTimeNanos -> {
    long cpuStart = System.nanoTime();
    long vsyncToStart = (cpuStart - frameTimeNanos) / 1_000_000;
    // vsyncToStart should be < 2ms (time from VSYNC to frame start)

    renderFrame();

    long renderTime = (System.nanoTime() - cpuStart) / 1_000_000;
    // renderTime should be < 8.33ms for 120Hz
});
```

### 7.3 GPU Profiling Tools

**Perfetto (system-level tracing):**
- Captures GPU, CPU, and system-level traces
- Shows frame-by-frame timing, GPU frequency, power states
- Available on all Android devices without special hardware
- Command: `perfetto -c /data/misc/perfetto-configs/terminal.pbtx -o /data/misc/perfetto-traces/terminal.perfetto-trace`

**Android GPU Inspector (AGI):**
- Desktop tool for profiling graphics workloads on Android
- Supports Qualcomm Adreno, ARM Mali, and Imagination PowerVR
- Frame-level debugger: step through draw calls, inspect textures, review shaders
- System profiler built on Perfetto
- **Limitation for OpenGL ES**: AGI translates GLES calls to Vulkan via ANGLE for tracing. Only GPU counters are supported for GLES apps currently.

**adb shell dumpsys gfxinfo (quick check):**

```bash
adb shell dumpsys gfxinfo <package> framestats
# Shows per-frame timing breakdown:
# - Input handling
# - Animation
# - Traversals
# - Draw
# - Sync
# - GPU completion
```

**GPU hardware counters (Qualcomm Adreno on Xiaomi 15T Pro):**

The Xiaomi 15T Pro uses a MediaTek Dimensity 9400, which has an ARM Immortalis-G925 GPU. For this GPU:

- Mali GPU counters via Perfetto or ARM Streamline
- Key counters: fragment shader cycles, texture cache misses, external memory reads
- Target: texture cache hit rate >95%, minimal external memory reads

### 7.4 Memory Budget for GPU Resources

```
Resource                    Size        Notes
─────────────────────────── ─────────── ──────────────────────────────
Grayscale atlas (R8)        1-4 MB      1-4 pages of 1024x1024
Color atlas (RGBA8)         1-4 MB      1-4 pages of 512x512
Instance buffer (glyphs)    320 KB      10K instances * 32 bytes
Instance buffer (bgs)       160 KB      10K instances * 16 bytes
Vertex buffer (shared quad) 96 bytes    6 vertices * 2 floats * 4 bytes/float (when no IBO)
Index buffer               12 bytes     6 uint16 indices (when using IBO)
Shader programs            ~50 KB       2-3 programs compiled
Uniform buffers            ~256 bytes   Projection, cell size, etc.
─────────────────────────── ─────────── ──────────────────────────────
Total GPU memory:           ~3-9 MB     Well within mobile budget

For reference:
- Xiaomi 15T Pro has 12 GB RAM (shared CPU/GPU)
- Typical mobile app GPU budget: 50-200 MB
- Terminal renderer uses <10 MB: negligible impact
```

---

## Appendix A: Zutty's Compute Shader Approach

An alternative architecture worth noting: Zutty uses **OpenGL ES 3.1 Compute Shaders** instead of the traditional vertex/fragment pipeline.

**Architecture:**
- Terminal grid stored as a Shader Storage Buffer Object (SSBO) directly in GPU memory
- Each cell contains: Unicode codepoint (16-bit), flags, foreground color, background color
- `glDispatchCompute(nCols, nRows, 1)` launches one compute instance per cell
- Each instance reads its cell data and the font atlas, then writes pixels directly to the output image
- Font atlas is a multi-layered 2D texture where layers = font variants (regular, bold, italic, bold-italic)
- A 256x256 lookup texture maps Unicode codepoints to atlas positions (2-byte texels)

**Advantages:**
- Zero CPU cost for vertex computation, atlas mapping, and per-character data transfer
- Massive GPU parallelism (every cell processed simultaneously)
- Simpler conceptual model (no vertex buffers, no instance data)

**Disadvantages:**
- Requires OpenGL ES 3.1 (Compute Shaders not in ES 3.0)
- Less flexible for decorations, mixed-size glyphs, cursor effects
- SSBO support varies across mobile GPUs
- Most Android devices from 2016+ support ES 3.1, but ES 3.0 is the safer target

**Verdict:** Compute shader approach is elegant but requires ES 3.1. For maximum compatibility and flexibility, the instanced rendering approach with ES 3.0 is recommended for an Android terminal renderer.

---

## Appendix B: Complete Rendering Pipeline Summary

```
┌─────────────────────────────────────────────────────────────┐
│                    FRAME RENDERING PIPELINE                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. VSYNC Signal (Choreographer callback)                    │
│     └─> Wake render thread                                   │
│                                                              │
│  2. State Acquisition (lock terminal mutex)                  │
│     ├─> Read dirty flags                                     │
│     ├─> Snapshot changed cells                               │
│     ├─> Read cursor position                                 │
│     ├─> Read selection range                                 │
│     └─> Release mutex (< 0.5ms)                              │
│                                                              │
│  3. Glyph Cache Update                                       │
│     ├─> For each new/changed glyph:                          │
│     │   ├─> Check glyph cache (hash lookup)                  │
│     │   ├─> If miss: rasterize with FreeType                 │
│     │   ├─> Allocate space in atlas (shelf packer)           │
│     │   ├─> Upload bitmap via glTexSubImage2D                │
│     │   └─> Store atlas coordinates in cache                 │
│     └─> Track dirty rect in atlas texture                    │
│                                                              │
│  4. Instance Buffer Construction                             │
│     ├─> Background pass: for each visible cell               │
│     │   └─> Write: gridPos, bgColor, flags                   │
│     ├─> Glyph pass: for each non-empty cell                  │
│     │   └─> Write: gridPos, atlasCoords, bearings,           │
│     │              fgColor, flags                             │
│     └─> Upload buffers via glBufferSubData                   │
│                                                              │
│  5. Draw Calls                                               │
│     ├─> glClear (or partial clear with scissor)              │
│     ├─> Bind background shader program                       │
│     ├─> Draw Call 1: backgrounds                             │
│     │   glDrawArraysInstanced(TRIANGLE_STRIP, 0, 4, nCells)  │
│     ├─> Enable alpha blending                                │
│     ├─> Bind glyph shader program                            │
│     ├─> Bind atlas texture(s)                                │
│     ├─> Draw Call 2: glyphs                                  │
│     │   glDrawArraysInstanced(TRIANGLE_STRIP, 0, 4, nGlyphs) │
│     ├─> Draw Call 3 (optional): decorations                  │
│     └─> Disable alpha blending                               │
│                                                              │
│  6. Present                                                  │
│     └─> eglSwapBuffers (or SwappyGL_swap for frame pacing)   │
│                                                              │
│  Total target: < 5ms GPU time, < 8.33ms wall time (120Hz)    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Appendix C: Key Source Code References

| Project | Relevant Files | Key Concepts |
|---------|---------------|-------------|
| **Alacritty** | `alacritty/src/renderer/mod.rs`, `display/damage.rs`, `res/glsl3/text.*.glsl` | Dual GL backend, shelf atlas, damage tracking, 2 draw calls |
| **Ghostty** | `src/renderer/Metal.zig`, `src/renderer/OpenGL.zig`, `src/font/` | 32-byte CellText instances, grayscale+color atlases, swap chain |
| **Kitty** | `kitty/fonts.c`, `kitty/decorations.c` | 3D texture array sprite cache, CPUCell/GPUCell split |
| **Contour** | `docs/internals/text-stack.md` | 3 atlas types, word-level shaping cache, text segmentation |
| **Warp** | Blog: "Adventures in Text Rendering", "How to Draw Styled Rectangles" | Lazy atlas fill, 3 sub-pixel offsets, distance field rects |
| **Zutty** | `src/renderer.cc` | Compute shader, SSBO cells, zero CPU rendering cost |
| **Rio** | Sugarloaf crate | Redux state machine, wgpu multi-backend, dirty line tracking |
| **Android** | libhwui font renderer | Multiple atlas sizes, PBO async upload, column packing |
| **etagere** | `crates.io/crates/etagere` | Shelf allocator for Rust, used by Firefox/WebRender |

---

## Sources

- [How Zutty works: Rendering a terminal with an OpenGL Compute Shader](https://tomscii.sig7.se/2020/11/How-Zutty-works)
- [Contour Terminal: A terminal emulator's text stack](https://contour-terminal.org/internals/text-stack/)
- [Warp: Adventures in Text Rendering: Kerning and Glyph Atlases](https://www.warp.dev/blog/adventures-text-rendering-kerning-glyph-atlases)
- [Warp: How to draw styled rectangles using the GPU and Metal](https://www.warp.dev/blog/how-to-draw-styled-rectangles-using-the-gpu-and-metal)
- [Warp: How Warp Works](https://www.warp.dev/blog/how-warp-works)
- [Alacritty DeepWiki](https://deepwiki.com/alacritty/alacritty)
- [Alacritty damage.rs source](https://github.com/alacritty/alacritty/blob/master/alacritty/src/display/damage.rs)
- [Alacritty new renderer PR #4373](https://github.com/alacritty/alacritty/pull/4373)
- [Ghostty Cell Rendering and Shaders DeepWiki](https://deepwiki.com/ghostty-org/ghostty/5.3-rendering-pipeline-and-shaders)
- [Ghostty Font System DeepWiki](https://deepwiki.com/ghostty-org/ghostty/4.2-font-rendering)
- [Kitty Font Rendering System DeepWiki](https://deepwiki.com/kovidgoyal/kitty/3.1-font-rendering-system)
- [Kitty GPU Sprite Cache DeepWiki](https://deepwiki.com/kovidgoyal/kitty/4.3-constants-and-runtime-settings)
- [Eight million pixels and counting - Improving texture atlas allocation in WebRender (etagere)](https://nical.github.io/posts/etagere.html)
- [Lisyarus blog: A simple texture atlas packing algorithm](https://lisyarus.github.io/blog/posts/texture-packing.html)
- [Android's Font Renderer by Romain Guy](https://medium.com/@romainguy/androids-font-renderer-c368bbde87d9)
- [EGLSurfaces and OpenGL ES - Android Source](https://source.android.com/docs/core/graphics/arch-egl-opengl)
- [SurfaceView and GLSurfaceView - Android Source](https://source.android.com/docs/core/graphics/arch-sv-glsv)
- [Android Frame Pacing Library (Swappy)](https://developer.android.com/games/sdk/frame-pacing)
- [High refresh rate rendering on Android](https://android-developers.googleblog.com/2020/04/high-refresh-rate-rendering-on-android.html)
- [Android GPU Inspector (AGI)](https://developer.android.com/agi)
- [FreeType: On slight hinting, proper text rendering, stem darkening and LCD filters](https://freetype.org/freetype2/docs/hinting/text-rendering-general.html)
- [How to render color emoji font with FreeType 2.5 (gist)](https://gist.github.com/jokertarot/7583938)
- [ARM OpenGL ES SDK: Instancing](https://arm-software.github.io/opengl-es-sdk-for-android/instancing.html)
- [LearnOpenGL: Instancing](https://learnopengl.com/Advanced-OpenGL/Instancing)
- [Samsung OpenGL ES Usage Recommendations](https://developer.samsung.com/galaxy-gamedev/resources/articles/opengl.html)
- [Android Textures optimization](https://developer.android.com/games/optimize/textures)
- [Rio Terminal - GitHub](https://github.com/raphamorim/rio)
- [Nerd Fonts rendering issues - Microsoft Terminal #14022](https://github.com/microsoft/terminal/issues/14022)
- [Alacritty partial rendering issue #5843](https://github.com/alacritty/alacritty/issues/5843)
- [etagere crate (shelf allocator)](https://docs.rs/etagere)
- [rusttype gpu_cache (LRU glyph cache)](https://docs.rs/rusttype/latest/rusttype/gpu_cache/index.html)
