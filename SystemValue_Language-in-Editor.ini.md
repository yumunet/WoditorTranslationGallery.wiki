By setting the `SystemValue_Language` key in the Editor.ini file to `1`, the untranslatable parts will be displayed in English.

**Editor.ini:**

```diff
- SystemValue_Language=0
+ SystemValue_Language=1
```

### Parts that will be translated into English

- Description of the value displayed when entering a normal numerical value or variable reference value in the command insertion window.
- Notation of variable reference values in command text (including when selecting the variable DB for the Set Variable and Condition commands).
- System variable names (System DB Types 5 and 6).
  *These can be translated freely. See [[System variable translation]].
- `【マップ一覧】` (in the map selection window).
- `非対応` (displayed when there is no key corresponding to the key code in the Key Input command).
