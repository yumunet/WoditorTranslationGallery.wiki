This page provides guidelines for translation.

## Basics

Make your translations as natural as possible. You don't need to keep the original sentence structure if it makes the translation sound unnatural.

Be sure to understand the context. Check how the translated text appears in the editor, and for commands, read the official manual to understand how they work.
Japanese often leaves out subjects and objects, and nouns don't usually indicate whether they are singular or plural. Make sure to fill in these details correctly based on the context.

Keep terminology consistent. See [[Glossary]].
Also, when UI labels, command names, variable names, or similar terms appear in text, make sure they match the actual translations.

If you're translating into a language other than English, checking the English translation in this repository may help you understand the meaning.

## Japanese-specific expressions

### Symbols

- `※` indicates a note. Depending on the context, replace it with `Note:`, `Caution:`, `Important:`, or `Tip:`, put the text in parentheses, or use another natural expression.
- `【】` indicates emphasis. If these brackets appear at the beginning of a sentence, remove them and use `:` to connect the enclosed text to the rest of the sentence. Otherwise, remove the brackets or replace them with `""`, depending on the context.
- `「」` indicates emphasis or quotation. Remove the brackets or replace them with `""`, depending on the context.
- `[]` may be used for emphasis. Remove the brackets or replace them with `""`, depending on the context.
- `～` indicates a range. Replace it with `-`. If only one number is given, use `+` instead (for example, change `1～` to `1+`).
- When `?` is used as a placeholder, replace it with `X` or another character.

### Version numbers

- Replace `Ver` with `the version` or `v`, depending on the context.
- However, when it is part of a product name, such as `WOLF RPG Editor Ver3`, simply remove it: `WOLF RPG Editor 3`.

## Styling

- Use title case for UI labels. Prepositions with four letters or fewer should be lowercase. Specifically, use the **Wikipedia** style in [Title Case Converter](https://titlecaseconverter.com/).
- However, use sentence case for sentences within UI labels.
