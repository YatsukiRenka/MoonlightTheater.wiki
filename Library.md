# Library

The library contains all materials used to draw characters: entries, palettes, art styles, presentation formats, and the rules between them. An official library is built in, and you can edit it on the “Library” page.

## Built-in content

The current official version is 0.2.3, with 26 settings rows, 387 entries, 105 palettes, 16 art styles, and 8 presentation formats.

Palettes are predefined sets, not colors chosen at random. Some use data from Sanzo Wada’s *A Dictionary of Color Combinations*. Sources and licenses are in the repository’s `library/` directory.

Starting in 0.2.3, the full-body, half-body, and bust single-figure presentations allow plain backgrounds, including leaving the background unspecified. Proportions are selected independently of the art style. See [[User Guide]] for available choices and restrictions.

## Editing

Select a row in the left pane of the “Library” page to:

- Add, edit, or delete entries.
- Adjust weights. The higher the weight, the more likely an entry is to be drawn. Entries with a weight of 0 are excluded from draws but can still be selected manually.
- Adjust exploration, the probability of optional rows (hair streaks, headwear, non-human traits, and props), and the history similarity threshold under “Generation rules”.

By default, only “Unspecified” has a weight for skin tone. To include a particular skin tone in random draws, assign it a weight.

An entry required by a rule cannot be deleted or assigned a weight of 0. The page rejects the change and explains why.

## Import and export

- **Export**: Generates a JSON file containing your manually added entries.
- **Import · Merge**: Adds materials. When IDs match, the local version and weight are kept. Manual entries are deduplicated by field. The current character, preferences, and locks are preserved.
- **Import · Replace**: Uses the file as the source of truth and creates a new character. Importing a library that differs from the official version counts as selecting that library, so it will no longer update automatically.

## Official library updates

When a new official library version is available:

- If you have not changed the library, it updates automatically and you are notified.
- If you have changed it, a dialog offers “Update library” or “Not now”. Updating merges your changes into the new version and lists anything that could not be merged. After you select “Not now”, the dialog will not appear again, and the entry point remains on the “Library” page.

Updates do not change existing history records. The current character on screen is carried over to the new version, preserving its number, rating, prompt edits, and locks.

Version 0.2.3 retires the built-in chibi art style. When an old character is brought into the new library for editing, the old chibi style moves to the default art style and “Chibi, two heads tall”. A saved chibi art style preference migrates the same way and keeps its art style lock. If the new library lacks the two-head entry, it uses that library’s default proportions. If a locked build conflicts with two-head proportions, unlock that row or choose compatible proportions. Existing history records retain their library version and saved prompt. If you edited the old chibi style, a merge update can keep it as a custom style.

Saved white backgrounds remain selected. Older characters with no saved proportions use standard proportions.

## File format

`library/official.json` uses format version 2. Row definitions, groups, prompt layouts, and rules are all stored in the data:

| Field | Description |
| --- | --- |
| `rows` | Declarations for each row: label, group, type, draw order, whether it is optional, entries excluded from prompts, and more |
| `groups` | Groups and their labels |
| `pools` | Entries for each row: `id`, `zh` / `en` / `ja`, `weight`, and `tags` |
| `palettes` | Palettes: three clothing colors (main, secondary, and accent), plus optional hair and eye colors |
| `styles`, `presentations`, `branches` | Art styles, presentation formats, and style branches |
| `promptLayout` | Which rows make up each prompt section and sentence |
| `rules.compatibility` | Restrictions between rows |
| `legacy` | Mappings from entries in older versions to entries in newer versions |

In entry text, `{main}`, `{sub}`, and `{accent}` are replaced with the color names from the selected palette. `library/releases/` stores historical versions for comparison during updates.
