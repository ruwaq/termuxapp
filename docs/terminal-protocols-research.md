# Investigacion Completa: Protocolos de Terminal Modernos (2025-2026)

Documento de referencia para la implementacion de un emulador de terminal moderno.

---

## 1. Compatibilidad VT/xterm Core

### 1.1 Jerarquia de Estandares VT

Los terminales DEC son compatibles hacia arriba. Cada generacion incluye
las capacidades de la anterior:

```
VT100 (1978) -> VT220 (1983) -> VT320 (1987) -> VT420 (1990) -> VT520 (1994)
```

**Nivel minimo requerido en 2026:** VT220 + extensiones xterm. La mayoria
de aplicaciones asumen `TERM=xterm-256color`.

### 1.2 Caracteres de Control C0 (obligatorios)

| Codigo | Hex  | Funcion                          |
|--------|------|----------------------------------|
| NUL    | 0x00 | Ignorado                         |
| BEL    | 0x07 | Campana / notificacion audible   |
| BS     | 0x08 | Retroceso (mover cursor izq.)    |
| HT     | 0x09 | Tabulacion horizontal            |
| LF     | 0x0A | Salto de linea                   |
| VT     | 0x0B | Procesado como LF                |
| FF     | 0x0C | Procesado como LF                |
| CR     | 0x0D | Retorno de carro                 |
| SO     | 0x0E | Invocar charset G1 (LS1)         |
| SI     | 0x0F | Invocar charset G0 (LS0)         |
| ESC    | 0x1B | Introductor de secuencia escape  |
| DEL    | 0x7F | Ignorado                         |

### 1.3 Caracteres de Control C1 (8-bit y equivalentes 7-bit)

| C1    | 8-bit | 7-bit   | Funcion                     |
|-------|-------|---------|-----------------------------|
| IND   | 0x84  | ESC D   | Index (cursor abajo)        |
| NEL   | 0x85  | ESC E   | Nueva linea                 |
| HTS   | 0x88  | ESC H   | Establecer tab stop         |
| RI    | 0x8D  | ESC M   | Reverse index               |
| SS2   | 0x8E  | ESC N   | Single shift G2             |
| SS3   | 0x8F  | ESC O   | Single shift G3             |
| DCS   | 0x90  | ESC P   | Device Control String       |
| CSI   | 0x9B  | ESC [   | Control Sequence Introducer |
| OSC   | 0x9D  | ESC ]   | Operating System Command    |
| ST    | 0x9C  | ESC \   | String Terminator           |
| APC   | 0x9F  | ESC _   | Application Program Command |

### 1.4 Secuencias CSI Core (todas obligatorias)

#### Movimiento de cursor

| Secuencia         | Nombre | Funcion                        |
|-------------------|--------|--------------------------------|
| `CSI n A`         | CUU    | Cursor arriba n lineas         |
| `CSI n B`         | CUD    | Cursor abajo n lineas          |
| `CSI n C`         | CUF    | Cursor adelante n columnas     |
| `CSI n D`         | CUB    | Cursor atras n columnas        |
| `CSI n E`         | CNL    | Inicio siguiente linea (+n)    |
| `CSI n F`         | CPL    | Inicio linea anterior (+n)     |
| `CSI n G`         | CHA    | Cursor a columna n             |
| `CSI l;c H`       | CUP    | Cursor a linea l, columna c    |
| `CSI l;c f`       | HVP    | Igual que CUP                  |
| `CSI 6 n`         | DSR    | Solicitar posicion cursor      |
| `ESC 7`           | DECSC  | Guardar estado cursor          |
| `ESC 8`           | DECRC  | Restaurar estado cursor        |

#### Borrado

| Secuencia    | Nombre | Funcion                           |
|--------------|--------|-----------------------------------|
| `CSI 0 J`    | ED     | Borrar desde cursor hasta fin     |
| `CSI 1 J`    | ED     | Borrar desde inicio hasta cursor  |
| `CSI 2 J`    | ED     | Borrar toda la pantalla           |
| `CSI 3 J`    | ED     | Borrar scrollback                 |
| `CSI 0 K`    | EL     | Borrar hasta fin de linea         |
| `CSI 1 K`    | EL     | Borrar desde inicio de linea      |
| `CSI 2 K`    | EL     | Borrar linea completa             |
| `CSI n X`    | ECH    | Borrar n caracteres               |

#### Edicion

| Secuencia    | Nombre | Funcion                      |
|--------------|--------|------------------------------|
| `CSI n L`    | IL     | Insertar n lineas            |
| `CSI n M`    | DL     | Eliminar n lineas            |
| `CSI n @`    | ICH    | Insertar n caracteres        |
| `CSI n P`    | DCH    | Eliminar n caracteres        |

#### Scrolling

| Secuencia       | Nombre  | Funcion                    |
|-----------------|---------|----------------------------|
| `CSI t;b r`     | DECSTBM | Establecer margenes scroll |
| `CSI n S`       | SU      | Scroll up n lineas         |
| `CSI n T`       | SD      | Scroll down n lineas       |

#### Tab stops

| Secuencia    | Funcion                    |
|--------------|----------------------------|
| `ESC H`      | Establecer tab en cursor   |
| `CSI 0 g`    | Limpiar tab en cursor      |
| `CSI 3 g`    | Limpiar todos los tabs     |

### 1.5 SGR - Select Graphic Rendition (`CSI n m`)

#### Atributos de texto

| Codigo | Reset | Efecto                    |
|--------|-------|---------------------------|
| 0      | -     | Reset todos                |
| 1      | 22    | Bold (negrita)             |
| 2      | 22    | Dim (atenuado)             |
| 3      | 23    | Italic (cursiva)           |
| 4      | 24    | Underline (subrayado)      |
| 5      | 25    | Blink (parpadeo)           |
| 7      | 27    | Reverse (invertir)         |
| 8      | 28    | Hidden (invisible)         |
| 9      | 29    | Strikethrough (tachado)    |
| 21     | 24    | Double underline           |
| 53     | 55    | Overline                   |

#### Colores 8/16 (obligatorio)

```
Foreground: 30-37 (normal), 90-97 (bright)
Background: 40-47 (normal), 100-107 (bright)
Default:    39 (fg), 49 (bg)
```

#### Colores 256 (obligatorio)

```
Foreground: CSI 38;5;{0-255} m
Background: CSI 48;5;{0-255} m
  Rangos: 0-7 standard, 8-15 bright, 16-231 cubo RGB 6x6x6, 232-255 grises
```

#### Truecolor 24-bit (obligatorio)

```
Foreground: CSI 38;2;R;G;B m    (o con colons: 38:2:R:G:B)
Background: CSI 48;2;R;G;B m    (o con colons: 48:2:R:G:B)
```

Deteccion: Variable `COLORTERM=truecolor` o `24bit`.

Soporte universal: kitty, alacritty, foot, ghostty, wezterm, iTerm2,
Windows Terminal, GNOME Terminal, todos los VTE, tmux 2.2+.

### 1.6 Modos DEC Privados Esenciales (`CSI ? n h/l`)

| Modo | Nombre   | Funcion                                    |
|------|----------|--------------------------------------------|
| 1    | DECCKM   | Modo cursor (application/normal)           |
| 5    | DECSCNM  | Video inverso                              |
| 6    | DECOM    | Modo origen (relativo a margenes)          |
| 7    | DECAWM   | Auto-wrap al final de linea                |
| 12   | -        | Cursor parpadeante                         |
| 25   | DECTCEM  | Mostrar/ocultar cursor                     |
| 47   | -        | Alternate screen buffer                    |
| 66   | DECNKM   | Keypad modo application                    |
| 69   | DECLRMM  | Margenes izquierdo/derecho                 |
| 80   | DECSDM   | Modo display Sixel                         |
| 1000 | -        | Mouse: enviar click                        |
| 1002 | -        | Mouse: cell motion tracking                |
| 1003 | -        | Mouse: all motion tracking                 |
| 1004 | -        | Focus events (in/out)                      |
| 1005 | -        | Mouse: modo UTF-8                          |
| 1006 | -        | Mouse: modo SGR (recomendado)              |
| 1007 | -        | Mouse: alternate scroll                    |
| 1015 | -        | Mouse: modo URXVT                          |
| 1016 | -        | Mouse: SGR pixel mode                      |
| 1034 | -        | Meta como 8vo bit                          |
| 1036 | -        | Meta envia ESC                             |
| 1047 | -        | Alt screen buffer (sin guardar cursor)     |
| 1048 | -        | Guardar cursor (DECSC)                     |
| 1049 | -        | Alt screen + guardar cursor (recomendado)  |
| 2004 | -        | Bracketed paste mode                       |
| 2026 | -        | Synchronized output                        |
| 2027 | -        | Emoji width mode (2 celdas)                |
| 2031 | -        | Color palette update notifications         |

### 1.7 Cursor Shape (DECSCUSR)

Secuencia: `CSI Ps SP q`

| Ps | Forma     | Parpadeo |
|----|-----------|----------|
| 0  | default   | default  |
| 1  | bloque    | si       |
| 2  | bloque    | no       |
| 3  | subrayado | si       |
| 4  | subrayado | no       |
| 5  | barra     | si       |
| 6  | barra     | no       |

### 1.8 Device Attributes

**Primary DA:** `CSI c` -> respuesta: `CSI ? 65;1;2;4;6;9;15;22 c`
(indica VT500 con caracteristicas soportadas)

**Secondary DA:** `CSI > c` -> respuesta: `CSI > Pp;Pv;Pc c`
(tipo terminal, version, parche)

**Tertiary DA:** `CSI = c` -> respuesta con DCS (identificador unico)

**Terminal name:** `CSI > q` -> respuesta: `DCS > | TermName version ST`

### 1.9 Character Sets (DECNRCM)

Seleccion de charsets en slots G0-G3:

```
ESC ( B  -> G0 = ASCII
ESC ( 0  -> G0 = DEC Special Graphics (line drawing)
ESC ) 0  -> G1 = DEC Special Graphics
```

Los caracteres de dibujo de linea (`ESC ( 0`) son esenciales para
programas como tmux, htop y muchas TUI.

### 1.10 Integracion con terminfo

El terminal debe proveer una entrada terminfo que describa sus
capacidades. Las capacidades criticas:

```
colors#256          - Numero de colores
pairs#65536         - Pares de colores
setaf/setab         - Set ANSI foreground/background
sgr0                - Reset atributos
smcup/rmcup         - Enter/exit alt screen
smkx/rmkx           - Enter/exit keypad mode
civis/cnorm         - Ocultar/mostrar cursor
cup                 - Cursor position
clear               - Limpiar pantalla
el/el1              - Erase line
ed                  - Erase display
ich/dch             - Insert/delete character
il/dl               - Insert/delete line
smacs/rmacs         - Enter/exit alt charset
Ss/Se               - Set/reset cursor style (extension)
Su                  - Styled underlines (kitty extension)
```

---

## 2. Kitty Keyboard Protocol

### 2.1 Motivacion

Los problemas del protocolo legacy de teclado en terminales:

- No hay forma de usar modificadores mas alla de Ctrl y Alt
- Codigos de escape ambiguos (misma secuencia para diferentes teclas)
- No se distingue press/release/repeat
- No se puede distinguir Esc solo del inicio de secuencia escape
- Ctrl+I = Tab, Ctrl+M = Enter (imposible diferenciar)

### 2.2 Formato de Escape Code

```
CSI unicode-key-code:alternate-keys ; modifiers:event-type ; text-as-codepoints u
```

Donde:
- `CSI` = bytes `0x1b 0x5b`
- Solo `unicode-key-code` es obligatorio
- Campos separados por `;`, subcampos por `:`

### 2.3 Codificacion de Modificadores

Valor transmitido = `1 + modificadores_activos`

| Modificador | Bit      | Valor |
|-------------|----------|-------|
| shift       | 0b1      | 1     |
| alt         | 0b10     | 2     |
| ctrl        | 0b100    | 4     |
| super       | 0b1000   | 8     |
| hyper       | 0b10000  | 16    |
| meta        | 0b100000 | 32    |
| caps_lock   | 0b1000000| 64    |
| num_lock    | 0b10000000| 128  |

Ejemplo: Ctrl+Shift = 1 + 1 + 4 = 6

### 2.4 Tipos de Evento

| Tipo    | Codigo | Descripcion          |
|---------|--------|----------------------|
| Press   | 1      | Default, se omite    |
| Repeat  | 2      | Tecla repetida       |
| Release | 3      | Tecla soltada        |

### 2.5 Progressive Enhancement (Mejora Progresiva)

Activar: `CSI = flags ; mode u`

| Flag    | Valor | Efecto                                        |
|---------|-------|-----------------------------------------------|
| Bit 0   | 1     | Disambiguar codigos escape                    |
| Bit 1   | 2     | Reportar tipos de evento (press/repeat/release)|
| Bit 2   | 4     | Reportar teclas alternativas                  |
| Bit 3   | 8     | Reportar TODAS las teclas como escape codes   |
| Bit 4   | 16    | Reportar texto asociado                       |

Modos de aplicacion:
- Mode 1: Set bits especificados, reset otros (default)
- Mode 2: Set bits especificados, dejar otros sin cambiar
- Mode 3: Reset bits especificados, dejar otros sin cambiar

### 2.6 Deteccion de Soporte

Consultar: `CSI ? u`
Respuesta: `CSI ? flags u` (flags actualmente activos)

Terminales legacy no responden = protocolo no soportado.

### 2.7 Stack de Modos (Push/Pop)

```
Push: CSI > flags u    (flags opcional, default 0)
Pop:  CSI < number u   (number opcional, default 1)
```

Stacks independientes para pantalla principal y alternativa.
Pop en stack vacio resetea todos los flags.

### 2.8 Teclas Funcionales Especiales

Las teclas que no producen texto usan codepoints del Private Use Area
(57344-63743) o valores legacy:

```
Escape: 27       Enter: 13       Tab: 9        Backspace: 127
Up: CSI A        Down: CSI B     Right: CSI C  Left: CSI D
Home: CSI H      End: CSI F
F1: SS3 P        F2: SS3 Q       F3: SS3 R     F4: SS3 S
F5-F12: CSI 15~, 17~, 18~, 19~, 20~, 21~, 23~, 24~
F13-F35: 57376-57398
Insert: CSI 2~   Delete: CSI 3~
PageUp: CSI 5~   PageDown: CSI 6~
```

Teclas de keypad numerico: KP_0 a KP_9 (57399-57408)
Teclas de modificador: Left Shift (57441), Right Shift (57447), etc.

### 2.9 Terminales que Implementan el Protocolo

**Terminales:**
- kitty, alacritty, foot, ghostty, iTerm2, Microsoft Terminal,
  rio, WezTerm, Warp, xterm.js

**Editores/Programas:**
- Neovim, Vim, Helix, Kakoune, Emacs (via kkp), Yazi, far2l,
  aerc

**Shells:**
- nushell, fish

**Librerias:**
- notcurses, crossterm, textual, vaxis, bubbletea

### 2.10 Complejidad de Implementacion

**Media-alta.** Requiere:
- Parser para el formato CSI u con subcampos
- Stack de modos por pantalla (main/alt)
- Mapeo de teclas fisicas a codepoints Unicode
- Generacion correcta de modificadores
- Manejo de encodings alternativos por layout de teclado
- Respuesta a queries de deteccion

---

## 3. Kitty Graphics Protocol

### 3.1 Formato del Escape Code

```
ESC _ G <control_data> ; <payload> ESC \
```

Usa APC (Application Programming Command). La mayoria de terminales
ignoran APCs desconocidos, haciendolo seguro.

- `control_data`: pares `clave=valor` separados por comas
- `payload`: datos binarios codificados en base64

### 3.2 Formatos de Imagen

| Clave `f` | Formato     | Requisitos                    |
|------------|-------------|-------------------------------|
| 24         | RGB 24-bit  | 3 bytes/pixel, requiere s,v   |
| 32         | RGBA 32-bit | 4 bytes/pixel, default, s,v   |
| 100        | PNG         | Dimensiones del PNG           |

Compresion: `o=z` para ZLIB deflate (antes de base64).

### 3.3 Modos de Transmision (clave `t`)

| Valor | Medio                    | Uso                          |
|-------|--------------------------|------------------------------|
| d     | Directo (en el escape)   | Remoto, universal            |
| f     | Archivo en filesystem    | Local, rapido                |
| t     | Archivo temporal         | Local, terminal lo borra     |
| s     | Memoria compartida POSIX | Local, mas rapido             |

**Seguridad:** el terminal debe rechazar device files, sockets, rutas en
`/proc`, `/sys`, `/dev`. Debe seguir symlinks pero rechazar loops.

### 3.4 Transmision Chunked

Para datos grandes que no caben en un solo escape code:

1. Codificar en base64
2. Dividir en chunks <= 4096 bytes (multiplos de 4 excepto ultimo)
3. Enviar con `m=1` todos excepto el final (`m=0`)
4. Solo el primer chunk necesita control data completa

### 3.5 Acciones

| Clave `a` | Accion                         |
|-----------|--------------------------------|
| t         | Transmitir (almacenar imagen)  |
| T         | Transmitir y mostrar           |
| p         | Mostrar imagen ya almacenada   |
| q         | Query (probar sin almacenar)   |
| d         | Eliminar imagen/placement      |
| f         | Transmitir frame de animacion  |
| a         | Controlar animacion            |
| c         | Composicion de frames          |

### 3.6 Display/Placement

| Clave | Funcion                                    |
|-------|--------------------------------------------|
| i     | Image ID (1-4294967295)                    |
| I     | Image number (terminal asigna ID real)     |
| p     | Placement ID (unico por imagen)            |
| c     | Columnas para rectangulo display           |
| r     | Filas para rectangulo display              |
| x,y   | Top-left del rectangulo fuente (pixels)    |
| w,h   | Dimensiones del rectangulo fuente          |
| X,Y   | Offset dentro de celda (pixels)            |
| z     | Z-index (negativo = debajo del texto)      |
| C=1   | No mover cursor despues de mostrar         |

### 3.7 Eliminacion

| Scope `d` | Efecto                                  |
|-----------|-----------------------------------------|
| a/A       | Todos los placements visibles           |
| i/I       | Por image ID (opcionalmente placement)  |
| c/C       | Placements en posicion del cursor       |
| p/P       | Placements en celda (x,y)              |
| z/Z       | Placements con z-index especifico       |
| x/X       | Placements intersectando columna x      |
| y/Y       | Placements intersectando fila y         |

Variantes mayuscula: liberan datos de imagen si no hay otros placements.

### 3.8 Animacion

- `a=f`: Transmitir frame (parcial o completo)
- `a=c`: Composicion entre frames (alpha blend o reemplazo)
- `a=a`: Control de animacion (play/stop/loop)
- `z`: Gap entre frames en milisegundos
- `v`: Control de loops (0=ignorar, 1=infinito, n>1=n-1 veces)

### 3.9 Unicode Placeholders

Para compatibilidad con apps que manejan celdas de texto:

- Caracter placeholder: U+10EEEE (Private Use Area)
- Color foreground: codifica Image ID
- Color underline: codifica Placement ID
- Diacriticos para fila/columna: U+0305 (row), U+030D (col)

### 3.10 Relative Placements (v0.31.0+)

Permiten posicionar imagenes relativas a otras:
- `P=<img_id>, Q=<placement_id>`: referencia padre
- `H=<celdas>`: offset horizontal
- `V=<celdas>`: offset vertical

### 3.11 Deteccion de Soporte

Enviar query `a=q` con datos dummy seguido de `CSI c` (device attributes).
Si la respuesta de graficos llega antes que DA, el protocolo esta soportado.

### 3.12 Terminales que lo Implementan

kitty, ghostty, Konsole, WezTerm, Warp, st (con patch), wayst,
iTerm2, xterm.js

### 3.13 Consideraciones para Movil

**Complejidad: Alta.** En Android:
- Usar transmision directa (sin shared memory en la mayoria de casos)
- Limitar cache de imagenes (12GB RAM, pero compartida con Android)
- PNG es el formato mas eficiente por red (menor payload)
- Las animaciones deben tener throttling para bateria
- GPU rendering para composicion con texto
- Considerar limite de texturas OpenGL ES

---

## 4. Sixel Graphics

### 4.1 Especificacion

Secuencia DCS para bitmap graphics introducida por DEC en 1983.

```
ESC P p1;p2;p3 q <sixel_data> ESC \
```

Los datos se organizan en tiras horizontales de 6 pixels de alto.
Cada columna se codifica como caracter ASCII (valor + 63).
Soporta RLE y colores via registros.

### 4.2 Vale la pena implementar en 2026?

**Probablemente no como prioridad, pero si como complemento.**

Argumentos a favor:
- Soporte amplio en herramientas existentes (chafa, libsixel, timg, img2sixel)
- xterm lo soporta nativamente
- Funciona via tmux con passthrough
- Mas simple que kitty graphics

Argumentos en contra:
- Kitty graphics es estrictamente superior (alpha, animacion, z-index)
- Rendimiento inferior (datos mas grandes, sin compresion nativa)
- No soporta transparencia nativa
- Limitado a 6 pixels de alto por tira

**Recomendacion:** Implementar kitty graphics como primario, Sixel como
fallback para compatibilidad. Prioridad: baja.

### 4.3 Herramientas que Usan Sixel

chafa, libsixel, timg, img2sixel, lsix, viu (fallback),
ranger (fallback), neofetch, w3m-img

---

## 5. iTerm2 Image Protocol

### 5.1 Formato

```
ESC ] 1337 ; File = [args] : <base64_data> BEL
```

Metodo multipart (v3.5+):
```
ESC ] 1337 ; MultipartFile = [args] BEL
ESC ] 1337 ; FilePart = <base64_chunk> BEL   (puede repetirse)
ESC ] 1337 ; FileEnd BEL
```

### 5.2 Parametros

| Parametro           | Valores           | Default        |
|---------------------|-------------------|----------------|
| name                | base64(filename)  | "Unnamed file" |
| size                | bytes             | (opcional)     |
| width               | N, Npx, N%, auto | auto           |
| height              | N, Npx, N%, auto | auto           |
| preserveAspectRatio | 0 o 1             | 1              |
| inline              | 0 o 1             | 0              |

Formatos soportados: cualquiera que el SO soporte (PNG, JPEG, GIF, etc.)

### 5.3 Cuando Usar vs Kitty Graphics

| Criterio          | iTerm2          | Kitty Graphics     |
|-------------------|-----------------|---------------------|
| Simplicidad       | Muy simple      | Mas complejo        |
| Animacion         | GIF basico      | Control total       |
| Alpha/composicion | No              | Si                  |
| Z-index           | No              | Si                  |
| Placements        | No              | Si                  |
| Soporte           | Amplio          | Creciendo           |
| SSH               | Base64 directo  | Chunked             |

**Recomendacion:** Implementar ambos. iTerm2 es mas facil y tiene
adopcion amplia. Kitty es mas potente.

### 5.4 Terminales con Soporte iTerm2 Images

iTerm2, WezTerm, mintty, Konsole, Terminology, Tabby, Hyper

---

## 6. OSC (Operating System Command) Sequences

### 6.1 Secuencias Esenciales (obligatorias)

#### OSC 0/1/2: Titulos

```
OSC 0 ; text ST    -> Cambiar titulo de ventana e icono
OSC 1 ; text ST    -> Cambiar titulo de icono
OSC 2 ; text ST    -> Cambiar titulo de ventana
```

#### OSC 4: Colores de paleta

```
OSC 4 ; index ; spec ST    -> Cambiar color de paleta
OSC 4 ; index ; ? ST       -> Consultar color actual
```

#### OSC 7: Directorio actual (Working Directory)

```
OSC 7 ; file://hostname/path ST
```

Usado por shell integration para tracking de CWD.
Critico para features como "abrir nueva pestana en mismo directorio".

#### OSC 8: Hyperlinks

```
OSC 8 ; params ; URI ST    -> Iniciar hyperlink
OSC 8 ; ; ST               -> Terminar hyperlink
```

Parametros opcionales: `id=ID` (para agrupar links split entre lineas).

**Adopcion masiva:** alacritty, foot, ghostty, iTerm2, kitty, WezTerm,
Windows Terminal, todos los VTE (GNOME Terminal, etc.), tmux 3.4+,
zellij 0.21+.

**Aplicaciones:** cargo, GCC 10+, ripgrep 14+, eza, fd, fzf, less,
groff (man pages), systemd, wget2.

#### OSC 10-12: Colores especiales

```
OSC 10 ; spec ST    -> Color foreground default
OSC 11 ; spec ST    -> Color background default
OSC 12 ; spec ST    -> Color del cursor
OSC 10 ; ? ST       -> Consultar foreground
OSC 11 ; ? ST       -> Consultar background
```

Soporte para queries es importante: permite a las apps detectar si el
terminal esta en modo oscuro o claro.

#### OSC 52: Acceso al Clipboard

```
OSC 52 ; target ; base64_data ST    -> Escribir al clipboard
OSC 52 ; target ; ? ST              -> Leer del clipboard
```

Target: `c` (clipboard), `p` (primary selection), `s` (select).

**Consideraciones de seguridad:** muchos terminales requieren confirmacion
del usuario para lectura. La escritura suele estar permitida.

#### OSC 104: Reset colores

```
OSC 104 ST              -> Reset todos los colores
OSC 104 ; index ST      -> Reset color especifico
```

#### OSC 110-119: Reset colores especiales

```
OSC 110 ST    -> Reset foreground
OSC 111 ST    -> Reset background
OSC 112 ST    -> Reset cursor color
```

### 6.2 Secuencias Importantes (alta prioridad)

#### OSC 9: Notificaciones (iTerm2 / ConEmu)

```
OSC 9 ; text ST                          -> Notificacion basica
OSC 9 ; progress ; state ST              -> Barra de progreso
OSC 9 ; progress ; level ; percent ST    -> Progreso con porcentaje
```

Estados de progreso: off, green, yellow, red, default, busy

#### OSC 99: Notificaciones avanzadas (kitty)

```
OSC 99 ; metadata ; payload ST
```

Metadata con pares key=value separados por `:`:
- `p=title|body|close|icon|buttons`
- `i=<identifier>` (UUID para multiplexers)
- `d=0|1` (0=incompleto, 1=mostrar)
- `u=0|1|2` (urgencia: baja/normal/critica)
- `o=always|unfocused|invisible`

Deteccion: `OSC 99 ; i=id:p=? ; ST`

#### OSC 133: Shell Integration (FinalTerm)

```
OSC 133 ; A ST    -> Inicio del prompt (FTCS_PROMPT)
OSC 133 ; B ST    -> Fin del prompt, inicio del comando (FTCS_COMMAND_START)
OSC 133 ; C ST    -> Comando ejecutandose (FTCS_COMMAND_EXECUTED)
OSC 133 ; D [;exit_code] ST    -> Comando terminado (FTCS_COMMAND_FINISHED)
```

Esto divide la terminal en zonas semanticas:
1. **Zona de prompt**: entre A y B
2. **Zona de comando**: entre B y C (texto ingresado por usuario)
3. **Zona de output**: entre C y D (salida del comando)

Features habilitados:
- Navegacion entre prompts (saltar al anterior/siguiente)
- Re-ejecutar comandos
- Seleccionar output de un comando
- Historial visual de comandos
- "Bloques" de comando (al estilo Warp)

Implementado por: iTerm2, kitty, foot, WezTerm, ghostty, Windows Terminal

### 6.3 Secuencias Complementarias

#### OSC 1337: iTerm2 Proprietary

```
OSC 1337 ; CursorShape=N ST          -> 0=block, 1=bar, 2=underline
OSC 1337 ; SetMark ST                -> Marcar posicion
OSC 1337 ; CurrentDir=path ST        -> Reportar directorio
OSC 1337 ; SetColors=key=value ST    -> Cambiar colores
OSC 1337 ; File=... ST               -> Imagen inline
OSC 1337 ; SetUserVar=name=b64 ST    -> Variable de usuario
OSC 1337 ; ReportCellSize ST         -> Consultar tamano de celda
OSC 1337 ; Copy=... ST               -> Clipboard
OSC 1337 ; ShellIntegrationVersion ST
OSC 1337 ; RemoteHost=user@host ST
OSC 1337 ; Block=attr ST             -> Code blocks (start/end)
```

---

## 7. Synchronized Output

### 7.1 Problema

Cuando una aplicacion actualiza la pantalla rapidamente, el terminal
puede renderizar estados intermedios causando "tearing" visual.

### 7.2 Solucion: Mode 2026

```
CSI ? 2026 h    -> BSU: Begin Synchronized Update (buffering)
CSI ? 2026 l    -> ESU: End Synchronized Update (flush)
```

Cuando BSU esta activo, el terminal procesa los datos de entrada pero no
actualiza la pantalla. Al recibir ESU, renderiza todo de una vez.

### 7.3 Deteccion de Soporte

```
CSI ? 2026 $ p    -> DECRQM query
```

Respuestas DECRPM:
- 0: Modo no reconocido (no soportado)
- 1: Set (soportado, updates bufferizados)
- 2: Reset (soportado, updates directos)

### 7.4 Timeout

No hay consenso sobre timeout. Se recomienda implementar uno razonable
(100-500ms) para que si BSU se envio pero ESU nunca llega, el terminal
no se "congele". Degradar graceful a output no sincronizado.

### 7.5 Soporte

**Implementado:** Contour, mintty, foot, WezTerm, iTerm2, kitty,
notcurses, Ghostty

**En progreso:** Windows Terminal, xterm.js

**Pendiente:** VTE/GNOME Terminal, Alacritty

### 7.6 Importancia

**Critica.** Sin synchronized output, aplicaciones TUI como Neovim,
htop, o cualquier interfaz basada en ncurses/crossterm puede mostrar
artefactos visuales durante actualizaciones rapidas.

---

## 8. Shell Integration Protocols

### 8.1 OSC 133: Semantic Zones

La base del shell integration moderno. Secuencia de eventos:

```
[OSC 133;A]  <-- Prompt empieza a dibujarse
$ comando    <-- Usuario escribe
[OSC 133;B]  <-- Prompt termina, comando empieza
[OSC 133;C]  <-- Comando se ejecuta (opcional: cmdline=url_encoded_cmd)
...output... <-- Salida del comando
[OSC 133;D;exit_code]  <-- Comando termina con exit code
[OSC 133;A]  <-- Siguiente prompt
```

### 8.2 OSC 7: Current Working Directory

```
OSC 7 ; file://hostname/current/working/directory ST
```

Permite al terminal saber en que directorio esta el shell.
Critico para "Open new tab in same directory".

### 8.3 Implementacion por Shell

**zsh:** Hooks `precmd` y `preexec`. Modifica PS1/PS2 con marcas OSC 133.

**bash:** Via variable ENV en modo POSIX, usa trap DEBUG.

**fish:** Eventos nativos `fish_prompt`, `fish_preexec`, `fish_postexec`.
Fish 3.8+ emite marcas propias.

### 8.4 Features Habilitados por Shell Integration

1. **Navegacion entre prompts** - Saltar al prompt anterior/siguiente
2. **Seleccion de output** - Seleccionar solo la salida de un comando
3. **Re-ejecucion** - Volver a ejecutar un comando previo
4. **Scroll to output** - Ver output en pager
5. **Command blocks** - Agrupar prompt+comando+output como bloque
6. **Notificacion de completado** - Avisar cuando un comando largo termina
7. **Directorio de trabajo** - Tracking de CWD actual

### 8.5 Modelo al Estilo Warp

Warp extiende el concepto con:
- Cada comando es un "bloque" independiente
- Los bloques se pueden colapsar, copiar, buscar
- Metadata adicional via DCS propietario
- Rendering inteligente (solo re-renderizar bloques modificados)

Para implementar algo similar:
1. Usar OSC 133 A/B/C/D para marcar zonas
2. Almacenar cada bloque (prompt+cmd+output) como entidad
3. Permitir scroll/busqueda/seleccion por bloque
4. Opcionalmente colapsar/expandir output largo

---

## 9. Unicode Support

### 9.1 Version de Unicode

En 2026, soportar al menos Unicode 15.1 (actual estandar estable).
Unicode 16.0 publicado en sept 2024.

### 9.2 Grapheme Cluster Handling

Un "caracter" visual (grapheme cluster) puede ser multiples codepoints:

```
e + \u0301      -> e (e con acento, 2 codepoints)
👨 + ZWJ + 💻  -> 👨‍💻 (1 grapheme cluster, 3+ codepoints)
🇪 + 🇸        -> 🇪🇸 (bandera, 2 regional indicators)
```

**Reglas criticas (TR29):**
- GB3: No romper entre CR y LF
- GB9: No romper antes de Extend o ZWJ
- GB9a: No romper antes de SpacingMark
- GB9c: Conjuntos Indic (consonante + virama + consonante)
- GB11: Emoji ZWJ sequences
- GB12-13: Regional Indicator pairs (conteo par/impar)
- GB999: Romper en todo lo demas

**Implementacion recomendada:** Tabla de estados basada en
Grapheme_Cluster_Break property de cada codepoint.

### 9.3 Character Width (wcwidth)

Las terminales usan celdas de ancho fijo. Cada caracter ocupa 1 o 2 celdas.

**East Asian Width (TR11):**

| Categoria   | Ancho | Ejemplos                  |
|-------------|-------|---------------------------|
| Narrow (Na) | 1     | ASCII, Latin              |
| Wide (W)    | 2     | CJK ideographs            |
| Fullwidth(F)| 2     | Fullwidth ASCII variants   |
| Halfwidth(H)| 1     | Halfwidth Katakana         |
| Ambiguous(A)| 1 o 2 | Depende del contexto       |
| Neutral (N) | 1     | Otros                     |

**Caracteres Ambiguos:** por defecto tratar como ancho 1. En contextos
East Asian, ancho 2. Configurable por el usuario (Mode 2027).

**Emoji:** En 2026, los emoji con Emoji_Presentation=Yes deben ocupar
2 celdas. Los emoji text-style (sin VS16) ocupan 1 celda.

### 9.4 Combining Characters

Los combining marks (Mn, Me categories) tienen ancho 0.
Se renderizan sobre el caracter base anterior.

Multiples combining marks pueden apilarse:
`a + \u0300 + \u0301 + \u0302` = a con 3 acentos.

### 9.5 Emoji con ZWJ Sequences

```
Persona + ZWJ + Laptop = 👨‍💻
Mujer + ZWJ + Cohete = 👩‍🚀
Piel_tono + ZWJ + Corazon + ZWJ + Piel_tono2 = pareja
```

Cada secuencia ZWJ completa debe ocupar 2 celdas y renderizarse como
un unico glifo (si la fuente lo soporta). Si no, fallback a
renderizar cada componente.

### 9.6 Bidirectional Text (BiDi)

**Complejidad: Muy alta.**

Arabe, Hebreo y otros scripts se escriben derecha-a-izquierda (RTL).
La mayoria de terminales NO implementan BiDi completo.

Opciones:
1. **No implementar** (como la mayoria) - los usuarios usan tools BiDi
2. **Implementacion basica** - reordenar caracteres RTL en cada linea
3. **Implementacion completa** (como mintty) - Unicode BiDi Algorithm

Mintty es el unico terminal con soporte BiDi robusto:
```
CSI 8 h       -> Modo BiDi implicito
CSI ? 2501 h  -> Auto-deteccion de direccion
CSI 1 k       -> LTR paragraph embedding
CSI 2 k       -> RTL paragraph embedding
```

**Recomendacion para v1:** No implementar BiDi. Agregar en v2 como
feature opcional. Es extremadamente complejo y la mayoria de TUI apps
no lo soportan.

### 9.7 Variation Selectors

```
U+FE0E  -> Text presentation (VS15)
U+FE0F  -> Emoji presentation (VS16)
```

`❤` (U+2764) + VS16 = ❤️ (emoji, 2 celdas)
`❤` (U+2764) + VS15 = ❤ (texto, 1 celda)

---

## 10. Extensiones Modernas

### 10.1 Colored and Styled Underlines (kitty extension)

```
CSI 4:0 m    -> Desactivar underline
CSI 4:1 m    -> Underline recto
CSI 4:2 m    -> Underline doble
CSI 4:3 m    -> Underline curvo (wavy)
CSI 4:4 m    -> Underline punteado
CSI 4:5 m    -> Underline discontinuo (dashed)
CSI 4 m      -> Underline recto (legacy)
CSI 24 m     -> Desactivar underline (legacy)
```

Color de underline:
```
CSI 58;5;N m        -> Color de underline (256)
CSI 58;2;R;G;B m    -> Color de underline (truecolor)
CSI 59 m            -> Reset color de underline
```

Deteccion via terminfo: capacidad booleana `Su`.

**Importancia: Alta.** Neovim usa wavy underlines para diagnosticos
(errores, warnings). Es una de las features mas visibles para
desarrolladores.

### 10.2 URL Detection and Highlighting

El terminal debe detectar URLs en el texto y:
1. Renderizarlas con underline (opcionalmente al hover)
2. Hacerlas clickeables (abrir en navegador)
3. Soportar OSC 8 para hyperlinks explicitos

Patrones comunes: http://, https://, file://, mailto:
Deteccion regex con limites de longitud para rendimiento.

### 10.3 Bracketed Paste Mode

```
CSI ? 2004 h    -> Activar
CSI ? 2004 l    -> Desactivar
```

Cuando esta activo, el texto pegado se envuelve en:
```
CSI 200 ~    -> Inicio del paste
<texto>
CSI 201 ~    -> Fin del paste
```

Permite a las aplicaciones distinguir texto pegado de tecleado.
**Obligatorio.** Casi todas las shells y editores modernos lo usan.

### 10.4 Focus Events

```
CSI ? 1004 h    -> Activar reportes de foco
CSI ? 1004 l    -> Desactivar
```

Cuando la ventana del terminal gana/pierde foco:
```
CSI I    -> Focus in (ventana recibe foco)
CSI O    -> Focus out (ventana pierde foco)
```

Usado por Neovim para auto-leer archivos modificados, tmux para
cambiar apariencia, etc. **Importante.**

### 10.5 Alternative Screen Buffer

```
CSI ? 1049 h    -> Entrar a alt screen (guardar cursor + limpiar)
CSI ? 1049 l    -> Salir de alt screen (restaurar cursor)
```

**Obligatorio.** Usado por Neovim, htop, less, man, y practicamente
toda aplicacion TUI.

### 10.6 Mouse Reporting

#### Modos de tracking

```
CSI ? 1000 h    -> Normal: reportar clicks
CSI ? 1002 h    -> Cell motion: reportar movimiento con boton presionado
CSI ? 1003 h    -> All motion: reportar todo movimiento
```

#### Formatos de reporte (elegir uno)

**SGR (Mode 1006) - RECOMENDADO:**
```
CSI < button ; x ; y M    -> Boton presionado
CSI < button ; x ; y m    -> Boton soltado
```

Ventajas: sin limite de coordenadas, distingue press/release.

**SGR Pixel (Mode 1016):**
```
CSI < button ; px ; py M    -> Coordenadas en pixels
```

Util para graficos y posicionamiento preciso.

**URXVT (Mode 1015):** legacy, no recomendado.

**Normal (default):** codifica en bytes, limitado a 223 columnas/filas.

#### Codificacion de botones (SGR)

| Valor | Boton                |
|-------|----------------------|
| 0     | Left click           |
| 1     | Middle click         |
| 2     | Right click          |
| 64    | Scroll up            |
| 65    | Scroll down          |
| +4    | Shift modificador    |
| +8    | Alt modificador      |
| +16   | Ctrl modificador     |
| 32+   | Motion event         |

### 10.7 Progress Bars (OSC 9;4 / ConEmu)

```
OSC 9 ; 4 ; state ; value ST
```

States:
- 0: Remove progress
- 1: Set value (green)
- 2: Error (red)
- 3: Indeterminate (busy)
- 4: Warning (yellow)

Se muestra tipicamente en la barra de titulo o taskbar del SO.

### 10.8 Color Palette Update Notifications

```
CSI ? 2031 h    -> Activar notificaciones de cambio de paleta
CSI ? 2031 l    -> Desactivar
CSI ? 996 n     -> Consultar modo actual (dark/light)
```

Respuestas:
```
CSI ? 997 ; 1 n    -> Modo oscuro
CSI ? 997 ; 2 n    -> Modo claro
```

Soportado por: Contour, Ghostty, kitty, Neovim, tmux, Helix, VTE.

**Importante** para que las apps se adapten automaticamente al cambiar
el tema del sistema (dark <-> light).

---

## 11. Testing y Validacion

### 11.1 vttest

Herramienta de diagnostico creada en 1983 (Per Lindberg).
18,000+ lineas de codigo. Valida:

- VT100/VT102 baseline
- VT220: charsets, conformance levels
- VT320, VT420, VT520: features avanzados
- xterm extensions
- ISO 6429 compliance
- Cursor, scroll, erase, color, character sets
- BCE (Background Color Erase)
- Line drawing, double-size characters
- Device attributes, status reporting

Uso: interactivo (menus) o como scripts automatizados.
Disponible en: `pkg install vttest` (Termux) o compilar desde source.

### 11.2 esctest (iTerm2)

Framework de testing de iTerm2, mas enfocado en secuencias modernas.
Tests programaticos en Python. Cubre OSC, CSI, DCS, y extensiones.

### 11.3 Terminal Feature Detection

Metodo general para detectar features desde una app:

```bash
# Truecolor
echo $COLORTERM  # "truecolor" o "24bit"

# Kitty keyboard protocol
printf '\e[?u'   # Esperar respuesta CSI ? flags u

# Kitty graphics
printf '\e_Ga=q,i=1,f=24,s=1,v=1;AAAA\e\\\e[c'
# Si respuesta de graficos llega antes de DA -> soportado

# Synchronized output
printf '\e[?2026$p'  # DECRQM -> respuesta indica soporte

# OSC 52 clipboard
printf '\e]52;c;?\e\\'  # Query clipboard

# Terminal name
printf '\e[>q'  # Respuesta DCS >| TermName ST
```

### 11.4 Herramientas de Testing Adicionales

- **terminal-colorsaurus** (Rust): detecta colores fg/bg del terminal
- **term-query** (Rust): queries de features al terminal
- **24-bit-color.sh**: test visual de truecolor
- **unicode-width** tests: verificar anchos de caracteres
- **Neovim :checkhealth**: verifica features del terminal

### 11.5 Estrategia de Testing Recomendada

1. **Fase 1:** Pasar vttest menus 1-8 (VT100-VT220 basico)
2. **Fase 2:** Colores (256, truecolor), cursor shapes, mouse SGR
3. **Fase 3:** Alt screen, bracketed paste, focus events, sync output
4. **Fase 4:** Kitty keyboard (probar con Neovim/fish)
5. **Fase 5:** OSC sequences (hyperlinks, clipboard, shell integration)
6. **Fase 6:** Graphics (kitty protocol, iTerm2 images)
7. **Fase 7:** Unicode edge cases (emoji ZWJ, wide chars, combining)

---

## 12. Resumen de Prioridades de Implementacion

### Prioridad Critica (MVP)

| Feature                          | Complejidad |
|----------------------------------|-------------|
| VT100/VT220 escape sequences    | Alta        |
| SGR (colores 256 + truecolor)   | Media       |
| Alt screen buffer (mode 1049)   | Baja        |
| Bracketed paste (mode 2004)     | Baja        |
| Cursor shapes (DECSCUSR)        | Baja        |
| Mouse SGR (mode 1006)           | Media       |
| OSC 0/1/2 (titulos)             | Baja        |
| UTF-8 + basic wcwidth           | Media       |
| terminfo entry                  | Media       |
| Line drawing chars (G0/G1)      | Baja        |

### Prioridad Alta (v1.0)

| Feature                         | Complejidad |
|---------------------------------|-------------|
| Synchronized output (2026)      | Baja        |
| Focus events (1004)             | Baja        |
| OSC 7 (current directory)       | Baja        |
| OSC 8 (hyperlinks)              | Media       |
| OSC 52 (clipboard)              | Media       |
| Kitty keyboard protocol         | Media-Alta  |
| Styled underlines (4:N, 58)     | Media       |
| Grapheme cluster handling        | Media       |
| Emoji width (2 celdas)          | Media       |
| OSC 10-12 (color queries)       | Baja        |
| OSC 104/110-119 (reset colors)  | Baja        |

### Prioridad Media (v1.x)

| Feature                         | Complejidad |
|---------------------------------|-------------|
| OSC 133 (shell integration)     | Media       |
| Kitty graphics protocol         | Alta        |
| iTerm2 image protocol           | Media       |
| OSC 9/99 (notifications)        | Media       |
| Color palette notifications     | Baja        |
| Mouse SGR pixel mode (1016)     | Baja        |
| Progress bars (OSC 9;4)         | Baja        |
| Dark/light mode detection       | Baja        |

### Prioridad Baja (v2.x)

| Feature                         | Complejidad |
|---------------------------------|-------------|
| Sixel graphics                  | Media       |
| Bidirectional text (BiDi)       | Muy Alta    |
| Animation support               | Alta        |
| Kitty OSC 5522 clipboard        | Media       |
| Multiple cursors                | Media       |
| File transfer protocol          | Alta        |
| Sound/audio                     | Baja        |

---

## 13. Matriz de Compatibilidad de Terminales Modernos

Features soportados por terminales de referencia (2025):

| Feature              | kitty | ghostty | alacritty | wezterm | foot | iTerm2 | Win Term |
|----------------------|-------|---------|-----------|---------|------|--------|----------|
| Truecolor            | si    | si      | si        | si      | si   | si     | si       |
| Kitty keyboard       | si    | si      | si        | si      | si   | si     | si       |
| Kitty graphics       | si    | si      | no        | si      | no   | si     | no       |
| iTerm2 images        | no    | no      | no        | si      | no   | si     | no       |
| Sixel                | no    | no      | no        | si      | si   | no     | no       |
| Styled underlines    | si    | si      | si        | si      | si   | si     | si       |
| OSC 8 hyperlinks     | si    | si      | si        | si      | si   | si     | si       |
| OSC 52 clipboard     | si    | si      | si        | si      | si   | si     | si       |
| OSC 133 shell integ. | si    | si      | no        | si      | si   | si     | si       |
| Sync output (2026)   | si    | si      | no        | si      | si   | si     | parcial  |
| Focus events         | si    | si      | si        | si      | si   | si     | si       |
| Bracketed paste      | si    | si      | si        | si      | si   | si     | si       |
| Mouse SGR            | si    | si      | si        | si      | si   | si     | si       |
| Mouse SGR pixel      | si    | si      | no        | si      | si   | si     | no       |
| OSC 99 notifications | si    | no      | no        | no      | no   | no     | no       |
| BiDi text            | no    | no      | no        | no      | no   | no     | no       |
| Color palette notify | si    | si      | no        | no      | no   | no     | no       |

---

## 14. Referencias y Fuentes

### Especificaciones Primarias
- ECMA-48 (ISO/IEC 6429): Control functions for coded character sets
- DEC VT220 Programmer Reference Manual
- DEC VT520 Video Terminal Programmer Information
- XTerm Control Sequences: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html

### Protocolos Modernos
- Kitty Keyboard Protocol: https://sw.kovidgoyal.net/kitty/keyboard-protocol/
- Kitty Graphics Protocol: https://sw.kovidgoyal.net/kitty/graphics-protocol/
- Kitty Underlines: https://sw.kovidgoyal.net/kitty/underlines/
- Kitty Desktop Notifications: https://sw.kovidgoyal.net/kitty/desktop-notifications/
- iTerm2 Escape Codes: https://iterm2.com/documentation-escape-codes.html
- iTerm2 Images: https://iterm2.com/documentation-images.html

### Estandares Unicode
- UAX #29 Grapheme Cluster Boundaries: https://unicode.org/reports/tr29/
- UAX #11 East Asian Width: https://unicode.org/reports/tr11/

### Adoption Trackers
- Truecolor: https://github.com/termstandard/colors
- OSC 8 Hyperlinks: https://github.com/Alhadis/OSC8-Adoption
- Synchronized Output: https://github.com/contour-terminal/contour/blob/master/docs/vt-extensions/synchronized-output.md

### Testing
- vttest: https://invisible-island.net/vttest/vttest.html
- esctest (iTerm2): https://gitlab.com/gnachman/iterm2/-/tree/master/tests/esctest
- mintty CtrlSeqs: https://github.com/mintty/mintty/wiki/CtrlSeqs
