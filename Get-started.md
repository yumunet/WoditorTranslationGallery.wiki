This page explains how to get started with translating WOLF RPG Editor.

First, WOLF RPG Editor consists of two programs: Editor.exe, which is used to edit games, and Game.exe, which runs games.
This page covers translating Editor.exe. Translating Game.exe is not officially supported.

## Basics

You can translate Editor.exe using the officially provided translation files (Editor.Lang.dll and two .txt files).
Download them from: https://silversecond.com/WolfRPGEditor/Download.shtml#dll

The package contains three files:

- Editor.Lang.dll: Main translation file
- Editor.Lang.SystemString.txt: Translation file for System String names
- Editor.Lang.SystemValue.txt: Translation file for System Variable names

Most of the translation work is done by editing Editor.Lang.dll with a tool such as Resource Hacker.
Download: https://www.angusj.com/resourcehacker/

To apply the translations, place the translated files in the same folder as Editor.exe.

## Editor.Lang.dll

When you open Editor.Lang.dll in Resource Hacker, you'll see various items in the tree.
The following four items need to be translated:

- `ETC` > `1691`: Content of the Start Guide shown at startup
- `Menu`: Menu bar and context menus
- `Dialog`: Dialog boxes (windows)
- `String Table`: Strings such as messages, tooltips, and command text

`Menu`, `Dialog`, and `String Table` use special syntax. Only translate the text inside `""`, and do not change anything else.
After translating, press the green ▶ button on the toolbar or F5 to compile, then press Ctrl+S to save.
For important notes, see [[Resource string notes]].

In `Dialog`, translated text often doesn't fit in the available space. For how to adjust the UI, see [[Approach to UI adjustments]].

Also, `ZIP` > `1666` and `1667` contain ZIP files of empty game data that can be created when the Data folder is missing.
The English translation of the empty data is maintained here, so feel free to take a look: https://github.com/yumunet/WoditorDataTranslations

### Using text files

You can edit Editor.Lang.dll directly in Resource Hacker, but it can be difficult to recover your work if the file becomes corrupted.
Using text files is safer and also makes it easier to update translations when WOLF RPG Editor is updated.

#### `ETC` > `1691` (.bin file)

Export:

1. Right-click the resource.
2. Select **Save \*.bin resource...**.

Import:

1. Right-click the resource and select **Replace Resource ...** (Ctrl+R).
2. Click **Select File...** and choose the .bin file.
3. Click **Replace**.

#### `Menu`, `Dialog`, `String Table` (.rc files)

Export:

1. Select a resource group.
2. Choose **Action** > **Save [ XXX ] Group to an RC file...**.

Import:

1. Select **Action** > **Add from Blank Script** (Ctrl+B).
2. Paste the contents of the .rc file.
3. Press F5 to compile.

In this repository, `Menu`, `Dialog`, and `String Table` are combined into a single MDS.rc file.
This way, you only need to import one .rc file for these three resource groups.

## Editor.Lang.SystemString/Value.txt

System Strings and System Variables are special values that can be used in games.
You can check their names in Types 5 and 6 of the System Database.

To translate their names, edit Editor.Lang.SystemString.txt and Editor.Lang.SystemValue.txt.

Important: **Keep each name within 40 characters.** Any characters beyond this limit won't be displayed in the editor.

## Updating translation files

When WOLF RPG Editor is updated, new text may be added or existing text may be changed.
In most cases, old translation files will still work with newer versions of WOLF RPG Editor.
However, if you want to maintain your translation, you'll need to update the translation files.

Follow these steps:

1. Download the latest translation files from the page linked in [Basics](#basics).
2. Export all the resources to text files as explained in [Using text files](#using-text-files).
3. Compare them with your previous translation files using a tool such as [WinMerge](https://winmerge.org/), and merge the changes.
4. Import the merged translation files into the new Editor.Lang.dll.

Note: The translation file version may not change even when WOLF RPG Editor itself is updated.
This usually means that the translation files haven't changed.
However, there may still be changes. In such cases, I usually export the .rc resources directly from Editor.exe and compare them with the previous version, just to be sure.

## Untranslatable text

Some parts of the editor cannot be translated through the translation files, such as the help text for Variable Reference Values in the Command Window.
You can change these to English by modifying Editor.ini.
For details, see [[Hidden options in Editor.ini]].
