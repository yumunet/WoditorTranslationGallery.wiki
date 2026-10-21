This page explains important points to note when translating resource strings.

## Line breaks

The characters `\r\n` and `\n` represent line breaks.

Both usually work, but I recommend keeping the same line break characters as the original.
In the English version, `\r\n` is used in most places.

## Escaping

When using quotation marks or backslashes in translated text, escape them:

- `"` → `\"`
- `\` → `\\`

## Format specifiers

Strings in the StringTable resource often contain characters such as `%s` and `%d`. These are called [format specifiers](https://learn.microsoft.com/en-us/cpp/c-runtime-library/format-specification-syntax-printf-and-wprintf-functions?view=msvc-170) in C/C++ and are replaced with values when WOLF RPG Editor runs.

When translating strings containing format specifiers, be sure to follow these two rules:

1. Never change the format specifiers or their order. Doing so can cause WOLF RPG Editor to crash.
2. When using a `%` character, write `%%` instead. Using `%` alone can also cause WOLF RPG Editor to crash.

Some newer strings use placeholders such as `<DIR>` instead of format specifiers.
These are simply replaced with text, so you can change their order. However, do not change the placeholders themselves.

## Other notes

- Strings separated by `;` are displayed as items in a combo box (drop-down list). Do not remove `;`, as it separates the items.
- Strings ending with `All files(*.*)|*.*||` are used for file type filters in file open/save dialogs. Since these affect which file extensions can be selected, do not change anything after the first `(`.
- Strings from ID 32771 onward include toolbar tooltips. Tooltips are limited to 80 characters, and any text beyond that will be cut off. When translating long strings, such as those with IDs 33084, 33085, and 32816, be sure to keep them within this limit.
