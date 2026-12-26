This page explains how to change the font used in the editor's UI.

## Version 3.396 or earlier

Simply edit the `FONT 9, "MS Shell Dlg"` part of the dialog box resource.
The `9` is the font size in points, and `"MS Shell Dlg"` is the font name.

However, changing the font also changes the dialog units (DLUs), which affects the UI size.

## Versions 3.500 to 3.599

Version 3.500 added font settings to the editor options, but the only available fonts were Meiryo UI and MS UI Gothic. From this version onward, changing `FONT` in a dialog box resource only affects the dialog units, not the displayed font.

In non-Japanese environments, text appears small and jagged because Meiryo UI falls back to MS UI Gothic. This makes these versions difficult to use for translation.

## Version 3.600 or later

Version 3.600 added Segoe UI to the editor options and made it possible to customize fonts through resource strings.

Segoe UI is a good choice for English and many other languages. However, at 96 DPI (100% Windows display scaling), the Medium setting uses a 7.5-point font, which is too small to read comfortably. The Large setting uses a 9-point font. Both settings also scale up the UI.

In the English version, I increased the Medium font size to 9 pt.

The table below lists the editor's font settings (as named in the English version) and their corresponding resource strings.

| Font Setting                 | ID    | String                                                             |
| :--------------------------- | :---- | :----------------------------------------------------------------- |
| Meiryo UI (Bold)             | 57608 | `Meiryo UI<>SIZE=87<>BOLD=1<>H_OFFSET=-1<>`                        |
| Meiryo UI (Large)            | 57614 | `Meiryo UI<>SIZE=100<>BOLD=0<>H_OFFSET=-1<>WIDTH=108<>`            |
| Meiryo UI (Medium) [Default] | 57605 | `Meiryo UI<>SIZE=90<>BOLD=0<>H_OFFSET=-1<>`                        |
| Meiryo UI (Small)            | 57607 | `Meiryo UI<>SIZE=80<>BOLD=0<>H_OFFSET=-1<>`                        |
| MS UI Gothic (Bold)          | 57610 | `MS UI Gothic<>SIZE=90<>BOLD=1<>H_OFFSET=0<>`                      |
| MS UI Gothic (Large)         | 57615 | `MS UI Gothic<>SIZE=100<>BOLD=0<>H_OFFSET=0<>WIDTH=108<>`          |
| MS UI Gothic (Medium)        | 57606 | `MS UI Gothic<>SIZE=90<>BOLD=0<>H_OFFSET=0<>`                      |
| MS UI Gothic (Small)         | 57609 | `MS UI Gothic<>SIZE=80<>BOLD=0<>H_OFFSET=0<>`                      |
| Segoe UI (Bold)              | 57613 | `Segoe UI<>SIZE=85<>BOLD=1<>H_OFFSET=-1<>WIDTH=110<>HEIGHT=106<>`  |
| Segoe UI (Large)             | 57638 | `Segoe UI<>SIZE=100<>BOLD=0<>H_OFFSET=-1<>WIDTH=110<>HEIGHT=105<>` |
| Segoe UI (Medium)            | 57611 | `Segoe UI<>SIZE=85<>BOLD=0<>H_OFFSET=-1<>WIDTH=110<>HEIGHT=106<>`  |
| Segoe UI (Small)             | 57612 | `Segoe UI<>SIZE=70<>BOLD=0<>H_OFFSET=-1<>`                         |

### Syntax

For example, here is the string for Segoe UI (Large), ID 57638:

```text
Segoe UI<>SIZE=100<>BOLD=0<>H_OFFSET=-1<>WIDTH=110<>HEIGHT=105<>
```

- Font name: The text before the first `<>`.
- `<>`: Separates parameters.
- `SIZE`: Font size in tenths of a point. For example, `SIZE=87` requests 8.7 pt.
- `BOLD`: Set to `1` to make the font bold.
- `H_OFFSET`: Adjusts the rounded font height in logical units. For example, `H_OFFSET=-1` subtracts one unit.
- `WIDTH`: Sets the width of controls and dialog boxes as a percentage.
- `HEIGHT`: Sets the height of controls and dialog boxes as a percentage.

### Actual font sizes

To check the font sizes in the original Japanese version, I retrieved the font handle using the WM_GETFONT message, then called the GetObject function to read `lfHeight` from the [LOGFONT structure](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/ns-wingdi-logfontw).
If you prefer a GUI tool, I recommend [Window Detective](https://windowdetective.sourceforge.io/).

The editor uses a negative `lfHeight` value to specify the character height in logical units.

```text
height = round(SIZE * DPI / 720) + H_OFFSET
scale = floor(DPI * globalScale * windowScale) / DPI
lfHeight = -floor(height * scale)
Font Size (pt) = -lfHeight * 72 / DPI
```

- `DPI`: The vertical DPI reported by Windows.
- `globalScale`: The editor's global scaling factor. For example, `1.25` represents 125%.
- `windowScale`: The per-window scaling factor.

The expression `SIZE * DPI / 720` is a simplified form of `(SIZE / 10) * (DPI / 72)`. The editor rounds the result to the nearest logical unit (with ties rounded up) before adding `H_OFFSET`. `floor` rounds down to the nearest integer.

The table assumes 96 DPI and the default setting of 100% for both global and per-window scaling.

| Font Setting          | `SIZE` | `H_OFFSET` | Height Calculation          | `lfHeight` | Actual Size |
| :-------------------- | -----: | ---------: | :-------------------------- | ---------: | ----------: |
| Meiryo UI (Bold)      |     87 |         -1 | `round(87 * 96 / 720) - 1`  |        -11 |     8.25 pt |
| Meiryo UI (Large)     |    100 |         -1 | `round(100 * 96 / 720) - 1` |        -12 |     9.00 pt |
| Meiryo UI (Medium)    |     90 |         -1 | `round(90 * 96 / 720) - 1`  |        -11 |     8.25 pt |
| Meiryo UI (Small)     |     80 |         -1 | `round(80 * 96 / 720) - 1`  |        -10 |     7.50 pt |
| MS UI Gothic (Bold)   |     90 |          0 | `round(90 * 96 / 720)`      |        -12 |     9.00 pt |
| MS UI Gothic (Large)  |    100 |          0 | `round(100 * 96 / 720)`     |        -13 |     9.75 pt |
| MS UI Gothic (Medium) |     90 |          0 | `round(90 * 96 / 720)`      |        -12 |     9.00 pt |
| MS UI Gothic (Small)  |     80 |          0 | `round(80 * 96 / 720)`      |        -11 |     8.25 pt |
| Segoe UI (Bold)       |     85 |         -1 | `round(85 * 96 / 720) - 1`  |        -10 |     7.50 pt |
| Segoe UI (Large)      |    100 |         -1 | `round(100 * 96 / 720) - 1` |        -12 |     9.00 pt |
| Segoe UI (Medium)     |     85 |         -1 | `round(85 * 96 / 720) - 1`  |        -10 |     7.50 pt |
| Segoe UI (Small)      |     70 |         -1 | `round(70 * 96 / 720) - 1`  |         -8 |     6.00 pt |
