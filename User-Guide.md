# User Guide

## Studio

1. Click “Draw” below the moon to reroll all unlocked settings at once. Drawing itself does not add anything to prompt history.
2. In the settings table, lock the rows you want to keep, reroll individual rows, or click the current value to choose an option or enter one manually.
3. Click “Generate” next to the ID to open “Full prompt” and add it to history. You can edit, copy, or rate the prompt directly.

Prompts follow the page language. The Chinese, English, and Japanese pages each generate prompts in their respective language.

In the wide three-column layout, a lock sits to the left of “Full prompt”. While it is locked, every “Draw” or “Replay this seed” generates the prompt at once: the prompt column stays open, and the “Generate” and “Collapse prompt” buttons are hidden. Editing settings updates the prompt as well. Click the lock again to unlock and go back to generating by hand. The lock state is remembered. Narrow layouts such as phones do not show the lock and keep the usual behavior. While locked, every drawn character is added to prompt history.

## Settings table

Settings are divided into six groups: color, face, hair, body and clothing, accessories, and composition, for a total of 26 rows.

- **Lock**: Locked rows are kept when drawing. Manually selecting or entering a value automatically locks that row.
- **Reroll one row**: The reroll button at the right of each row changes only that row.
- **Enter manually**: The options list for each row ends with “Enter manually”. New entries are saved to the Library. An English translation is optional.
- **Unspecified**: The first option for most rows is “Unspecified”. When selected, the row is omitted from the prompt and stays out of the draw, making it suitable when you want a reference image or the model to decide. Skin tone defaults to “Unspecified”.
- **Rule interactions**: Some options constrain one another. For example, ear-length short hair cannot be tied into high twin ponytails, and posters cannot use a pure white background. Your selected values take priority. Conflicting unlocked rows are rerolled automatically, with a notice showing which row changed. If a conflicting row is locked, your choice is rejected.

“Proportions” defaults to “standard proportions”, which adds no text to the prompt. You can select “Chibi, two heads tall” or “Chibi, three heads tall” with any art style. Your choice stays fixed through draws and when you unlock other rows. With either chibi proportion, “Build” is limited to unspecified, petite, or compact. If you locked an incompatible build, unlock that row before choosing the proportions.

## Presentation and background

“Presentation” describes only the framing. The “Background and scene” row determines the background, and rules coordinate the two:

| Presentation | Background | Image size |
| --- | --- | --- |
| Full-body single figure / Half-body single figure / Bust portrait | Plain background or background not specified | Unchanged |
| Character avatar | Plain background or background not specified | Automatically changed to square |
| Full-body scene illustration / Half-body scene illustration | Scene or background not specified | Unchanged |
| Landscape single-figure poster | Any background except pure white, or background not specified | Automatically changed to landscape |
| Portrait single-figure poster | Any background except pure white, or background not specified | Automatically changed to portrait |

Plain backgrounds include pure white, a pale solid colour, a pale gradient, geometric colour blocks, and a soft blurred background. Select “background not specified” by hand.

Image size is adjusted once, when you switch presentation. Later manual changes to another size are kept. The Images drawer shows a reminder and a one-click button to restore the size.

Choose “background not specified” in “Background and scene” to leave the background sentence out of the prompt. If you choose “Transparent” under “Background” in “Advanced image settings” on a model that supports transparency, the app removes the background sentence from the outgoing request when it can identify one intact, standalone occurrence. The image drawer shows the wording it will omit below the background option. Edited background wording, repeated sentences, and ambiguous matches are left as written. Inpainting uses its own prompt, and retries use the original job prompt. The prompt displayed and copied in Studio stays as written. Image history keeps the prompt actually sent.

## Seeds and IDs

Each character has an ID. Click the ID to enter a seed:

- If the seed has a saved record and the original character matches all current locked values, the original character is restored.
- In all other cases, a character is generated using the current library, settings, and locked values, skipping the historical similarity check.

Both cases preserve the current locked items, as well as the fixed style branch and art style.

## Share a character or image

Click “Share” in the viewer, then “Copy link” when it’s available. The link’s URL fragment (after `#`) carries the character’s seed, selections, prompt, language, library version, and any custom materials used by that character. It can also include the model name and image size. The link contains no image, API key, or reference image. Opening the link asks for confirmation. Choose “Import” to edit the character in Studio. You can undo the import. Importing never starts image generation.

If your browser supports it, “Share via device” opens the system share sheet with the image and any available character link, or “Copy image” copies the image as PNG. Images without character settings can be shared as images only.

Sharing uses the local original or the original already loaded in the viewer. Otherwise it uses the local preview and shows its dimensions. Sharing never starts a new download.

## Settings

Text and number fields in “Settings” save when you leave the field or press Enter. Checkboxes and menus save when changed. A successful change briefly shows “Saved”. The API connection editor verifies connections automatically where supported and saves once required verification and model selection are complete. Click “Done” to close it.

Use “Sync now” under “Settings → Storage & Backup” to sync the cloud gallery manually. See [[History and Backup]] for sync requirements and Drive backup management.

## Page layout

- Studio has three columns: moon, settings, and prompt. When the prompt is collapsed, the first two columns are sized 4∶6. When expanded, the three columns are sized 2∶4∶4.
- When the window is smaller than 1440 × 900, the whole page scales down proportionally, to a minimum of 75%. At widths below 960, it switches to the mobile layout.
- The header provides navigation, light and dark themes, and a language switcher. The footer provides a legend and keyboard shortcuts: `R` draws, `G` generates, `C` copies, and `Ctrl+Z` undoes.

- On phones, Studio shows the character design view when you enter it or restore a character from history. If you already have a prompt, use “View prompt” to open it. On wide screens you can pin the image drawer. See [[Image Generation]].

## The moon and star chart

The moon always shows the near side of the Moon. The seed determines the lunar phase, the tilt of the terminator, and the location of the glow. The color palette determines the ink color. After a draw, the moon completes one lunar cycle. If the browser does not support WebGL2, the moon uses Canvas 2D or SVG. When “Reduce motion” is enabled, the star chart is still.
