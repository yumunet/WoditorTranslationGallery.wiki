This page explains some hidden options in Editor.ini that are useful for translation.

## CommandViewType

Setting `CommandViewType` to `1` changes how the command text is displayed for the Condition (Number) and Condition (String) commands.

```ini
CommandViewType=1
```

Since the word order of these command texts cannot be changed through translation, this setting can make them easier to understand in languages such as English.

|Off|On|
|-|-|
|<img width="373" height="396" alt="off" src="https://github.com/user-attachments/assets/398d28a5-02a9-461c-8a19-d2cc50e8fb5b" />|<img width="373" height="396" alt="on" src="https://github.com/user-attachments/assets/61ab05f3-ab7a-4da6-9937-ea2e65c30b6e" />|

## SystemValue_Language

Setting `SystemValue_Language` to `1` makes some parts of the editor that cannot be translated through translation files appear in English.

```ini
SystemValue_Language=1
```

### Parts displayed in English

- Help text shown when entering numbers in the Command Window's input fields.
- How Variable Reference Values appear in command text after you enter them. This also applies when using the Variable Database in the Set Variable and Condition (Number) commands.
- System String and System Variable names (Types 5 and 6 in the System Database).
  These can be translated separately using Editor.Lang.SystemString.txt and Editor.Lang.SystemValue.txt.
- `【マップ一覧】` in the Map Selection window.
- `非対応` (shown when no key matches the key code in the Key Input command).
