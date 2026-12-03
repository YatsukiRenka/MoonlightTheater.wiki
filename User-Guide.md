# User Guide

## Studio

1. Click “Draw” below the moon to reroll all unlocked settings at once. Drawing itself does not add anything to prompt history.
2. In the settings table, lock the rows you want to keep, reroll individual rows, or click the current value to choose an option or enter one manually.
3. Click “Generate” next to the ID to open “Full prompt” and add it to history. You can edit, copy, or rate the prompt directly.

Prompts follow the page language. The Chinese, English, and Japanese pages each generate prompts in their respective language.

In the wide three-column layout, a lock sits to the left of “Full prompt”. While it is locked, every “Draw” or “Replay this seed” generates the prompt at once: the prompt column stays open, and the “Generate” and “Collapse prompt” buttons are hidden. Editing settings updates the prompt as well. Click the lock again to unlock and go back to generating by hand. The lock state is remembered. Narrow layouts such as phones do not show the lock and keep the usual behavior. While locked, every drawn character is added to prompt history.

## Settings table

Settings are divided into six groups: color, face, hair, body and clothing, accessories, and composition, for a total of 25 rows.

- **Lock**: Locked rows are kept when drawing. Manually selecting or entering a value automatically locks that row.
- **Reroll one row**: The reroll button at the right of each row changes only that row.
- **Enter manually**: The options list for each row ends with “Enter manually”. New entries are saved to the Library. An English translation is optional.
- **Unspecified**: The first option for most rows is “Unspecified”. When selected, the row is omitted from the prompt and stays out of the draw, making it suitable when you want a reference image or the model to decide. Skin tone defaults to “Unspecified”.
- **Rule interactions**: Some options constrain one another. For example, ear-length short hair cannot be tied into high twin ponytails, and posters cannot use a pure white background. Your selected values take priority. Conflicting unlocked rows are rerolled automatically, with a notice showing which row changed. If a conflicting row is locked, your choice is rejected.

## Presentation and background

“Presentation” describes only the framing. The “Background and Scene” row determines the background, and rules coordinate the two:

| Presentation | Background | Image size |
| --- | --- | --- |
| Single-character full-body illustration on white / half-body portrait / bust portrait | Pure white only | Unchanged |
| Character portrait | Simple background or Unspecified | Automatically changed to square |
| Scene full-body illustration / scene half-body illustration | Must be a scene | Unchanged |
| Landscape single-character poster | Pure white not allowed | Automatically changed to landscape |
| Portrait single-character poster | Pure white not allowed | Automatically changed to portrait |

Image size is adjusted once, when you switch presentation. Later manual changes to another size are kept. The Images drawer shows a reminder and a one-click button to restore the size.

## Seeds and IDs

Each character has an ID. Click the ID to enter a seed:

- If the seed has a saved record and the original character matches all current locked values, the original character is restored.
- In all other cases, a character is generated using the current library, settings, and locked values, skipping the historical similarity check.

Both cases preserve the current locked items, as well as the fixed style branch and art style.

## Page layout

- Studio has three columns: moon, settings, and prompt. When the prompt is collapsed, the first two columns are sized 4∶6. When expanded, the three columns are sized 2∶4∶4.
- When the window is smaller than 1440 × 900, the whole page scales down proportionally, to a minimum of 75%. At widths below 960, it switches to the mobile layout.
- The header provides navigation, light and dark themes, and a language switcher. The footer provides a legend and keyboard shortcuts: `R` draws, `G` generates, `C` copies, and `Ctrl+Z` undoes.

## The moon and star chart

The moon always shows the near side of the Moon. The seed determines the lunar phase, the tilt of the terminator, and the location of the glow. The color palette determines the ink color. After a draw, the moon completes one lunar cycle. If the browser does not support WebGL2, the moon uses Canvas 2D or SVG. When “Reduce motion” is enabled, the star chart is still.
