# Translating RGMP

Every string RGMP shows lives in this folder, one file per language. Anyone can fix a translation
or add a new language with a pull request, and the next version of the player ships it.

```
localization/
  RGMP/Localizable/<language>.xcstrings     the player's interface
  RGMP/InfoPlist/<language>.xcstrings       what macOS shows for the player (one string)
  Plugins/<Name>/Localizable/<language>.xcstrings   a plugin's interface
  Plugins/<Name>/InfoPlist/<language>.xcstrings     its name and description
```

The player is translated into English, Russian, German, French and Japanese by its author. Any
other language is a translator's.

## The files

Each file is an Xcode String Catalog holding every string of the player, with the translations of
its own language only. In the English file the value is the original; in every other file the
English original of each string is in its `comment`, so you can work in Xcode's catalog editor or
straight in the GitHub web editor:

```json
"about.author" : {
  "comment" : "Author:",
  "extractionState" : "manual",
  "localizations" : {
    "de" : {
      "stringUnit" : {
        "state" : "translated",
        "value" : "Autor:"
      }
    }
  }
},
```

A string nobody has translated yet has no `localizations` at all. The player shows it in English.

## Fixing a translation

Change the `value` and open a pull request. Change nothing else in the entry.

## Adding a language

1. Copy `RGMP/Localizable/en.xcstrings` to `RGMP/Localizable/<code>.xcstrings`, where the code is
   the language's code as macOS knows it: `es`, `it`, `pt-BR`, `zh-Hans`, `uk`.
2. In every entry you translate, rename `"en"` under `localizations` to your code and replace the
   value. Entries you do not translate can stay as they are in English or lose their
   `localizations`: either way the player shows them in English.
3. Open a pull request. A partial translation is welcome; the rest can come later from you or
   someone else.

The plugins' folders work the same way, and a language may cover only some of them.

## What is checked before a translation is taken

- **Placeholders stay as they are.** `%@`, `%lld`, `%1$@` and the like are where the player puts a
  name or a number, and each one must keep its type and number of the English string: a wrong one
  would crash the player. Their order may change only with positions (`%2$@ ... %1$@`).
- **Plural forms** go under `variations` > `plural` with the categories your language uses (`one`,
  `few`, `many`, `other` and so on), and `other` is always there.
- **No long dashes.** The player uses the plain hyphen `-` in every language.
- **The files stay one language each**, and `comment` is not read back: it is rewritten from the
  English at every release.

Do not edit `.exported`: the release script writes it, and it marks what each release published.
