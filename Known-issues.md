This page explains known UI issues in WOLF RPG Editor.

All of these issues have been reported in the official bug report thread and may be fixed in future updates.

## Edit Event Command window shrinks in non-Japanese Windows environments

The Edit Event Command window appears when you edit a command in the Map or Common Event Editor.
However, this window becomes smaller in non-Japanese Windows environments.

**Japanese Windows:**  
<img width="509" height="443" alt="Edit Event Command window in a Japanese Windows environment" src="https://github.com/user-attachments/assets/11001a89-e5fa-4711-a0d3-456e3d3c6aa5" />

**English Windows:**  
<img width="438" height="390" alt="Smaller Edit Event Command window in an English Windows environment" src="https://github.com/user-attachments/assets/33d555fb-bfa2-4436-af4f-c797ab8bb59b" />

More precisely, the window seems to use dialog units based on the Windows system font, so its size varies depending on the language.
I think it uses Yu Gothic UI in Japanese environments and MS Shell Dlg 2 (Tahoma) in English environments. However, this is only based on the results of WM_GETFONT, so I can't confirm it.

Bug report thread #15: [197-198](https://silversecond.com/WolfRPGEditor/BBS/BBS_patio.cgi?mode=view2&f=108&no=197-198), [204-205](https://silversecond.com/WolfRPGEditor/BBS/BBS_patio.cgi?mode=view2&f=108&no=204-205)

## Bottom of command text is cut off

When using Segoe UI at 12 pt, the bottoms of letters such as `g`, `j`, and `y` are cut off in the command text displayed in the Map and Common Event Editors.
The selected command seems to display the full text correctly.

<img width="117" height="41" alt="Bottoms of letters cut off in command text using Segoe UI" src="https://github.com/user-attachments/assets/787f5c56-f6e9-4e7f-9004-4359fe6d8468" />

More precisely, the row height is fixed regardless of the font type or size.

Bug report thread #15: [251-252](https://silversecond.com/WolfRPGEditor/BBS/BBS_patio.cgi?mode=view2&f=108&no=251-252)
