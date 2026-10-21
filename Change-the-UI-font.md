This page explains how to change the font used in the editor's UI.

## Version 3.396 or earlier

Simply edit the `FONT 9, "MS Shell Dlg"` part of the dialog box resource.
The `9` is the font size, and `"MS Shell Dlg"` is the font name.

However, changing the font also changes the dialog units (DLUs), which affects the UI size.

## Versions 3.500 to 3.599

Version 3.500 added font settings to the editor options, but the only available fonts were Meiryo UI and MS UI Gothic. From this version onward, changing `FONT` in a dialog box resource only affects the dialog units, not the displayed font.

Since Meiryo UI falls back to MS UI Gothic in non-Japanese environments, the text appears small and jagged. This makes these versions difficult to use for translation.

## Version 3.600 or later

Version 3.600 added Segoe UI to the editor options and made it possible to customize fonts through resource strings.

Segoe UI is a good choice for English and many other languages. However, the Medium setting uses a 10-point font, which is too small to read comfortably. The Large setting uses a 12-point font, but it also scales up the UI.
In the English version, I increased the Medium font size to 12 pt.

The font settings in the editor options (names translated from Japanese for readability) and their resource strings are listed below.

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

For example, here is the string for ID 57638:

```text
Segoe UI<>SIZE=100<>BOLD=0<>H_OFFSET=-1<>WIDTH=110<>HEIGHT=105<>
```

- Font name: The text before the first `<>`.
- `<>`: Separates parameters.
- `SIZE`: Font size as a percentage of the base size (13 pt by default, adjusted by `H_OFFSET`).
- `BOLD`: Set to `1` to make the font bold.
- `H_OFFSET`: Adjusts the base font size of 13 pt. For example, `H_OFFSET=-1` changes it to 12 pt.
- `WIDTH`: Sets the width of controls and dialog boxes as a percentage.
- `HEIGHT`: Sets the height of controls and dialog boxes as a percentage.

### Actual font sizes

I checked the actual font sizes in the original Japanese version using the WM_GETFONT message and Windows APIs.
If you want to check them with a GUI tool, I recommend [Window Detective](https://windowdetective.sourceforge.io/).

The calculated sizes don't always follow the usual rounding rules. For example, both 10.44 and 10.4 become 11 pt, while 8.4 becomes 8 pt. I haven't determined the exact rule.

| Font Setting          | `SIZE` | `H_OFFSET` | Calculation                   | Actual Size |
| :-------------------- | -----: | ---------: | :---------------------------- | ----------: |
| Meiryo UI (Bold)      |     87 |         -1 | (13 - 1) * (87 / 100) = 10.44 |       11 pt |
| Meiryo UI (Large)     |    100 |         -1 | (13 - 1) * (100 / 100) = 12   |       12 pt |
| Meiryo UI (Medium)    |     90 |         -1 | (13 - 1) * (90 / 100) = 10.8  |       11 pt |
| Meiryo UI (Small)     |     80 |         -1 | (13 - 1) * (80 / 100) = 9.6   |       10 pt |
| MS UI Gothic (Bold)   |     90 |          0 | 13 * (90 / 100) = 11.7        |       12 pt |
| MS UI Gothic (Large)  |    100 |          0 | 13 * (100 / 100) = 13         |       13 pt |
| MS UI Gothic (Medium) |     90 |          0 | 13 * (90 / 100) = 11.7        |       12 pt |
| MS UI Gothic (Small)  |     80 |          0 | 13 * (80 / 100) = 10.4        |       11 pt |
| Segoe UI (Bold)       |     85 |         -1 | (13 - 1) * (85 / 100) = 10.2  |       10 pt |
| Segoe UI (Large)      |    100 |         -1 | (13 - 1) * (100 / 100) = 12   |       12 pt |
| Segoe UI (Medium)     |     85 |         -1 | (13 - 1) * (85 / 100) = 10.2  |       10 pt |
| Segoe UI (Small)      |     70 |         -1 | (13 - 1) * (70 / 100) = 8.4   |        8 pt |
