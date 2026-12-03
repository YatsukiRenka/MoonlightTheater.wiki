# Reference Images and Inpainting

## References

Below the row with the Generate button in the image drawer, **References** lets you add multiple PNG, JPEG, or WebP images with **Add reference images**. Reference images stay in the list until you remove them.

**Draw the character in the reference image** (shown when references are present, on by default): Adds “Draw the character shown in the reference image; her appearance follows the reference. The text below only adds the outfit, pose and art style.” before the prompt. Without this sentence, models often draw a different person based on the full prompt, and the reference image has little effect. Turn this option off when the reference image is for its art style or outfit rather than the character.

This sentence belongs to that image generation job. It is included in history, retries, and **Copy prompt** in the viewer. The prompt in Studio stays unchanged.

Reference images work without a mask.

## Inpainting

Redraw only part of a reference image while keeping the rest unchanged. This applies to the first reference image.

1. Click **Paint an edit area** on the reference image row.
2. Use your finger or mouse to paint the area you want to change. Tools include a brush, eraser, five brush sizes, undo for one stroke, and clear.
3. Under **What to redraw**, check the setting rows to include in the painted area, for example, only **Outfit**. You can also add a sentence under **Additional instructions**.
4. Click **Done**, then **Generate**.

The prompt sent for this type of job is “Repaint only the area of the reference image marked by the mask; keep everything else exactly as in the reference. In the masked area draw:” followed by the content you selected. It does not send the full character prompt or the sentence “Draw the character shown in the reference image; her appearance follows the reference. The text below only adds the outfit, pose and art style.” No request is sent if you select no content.

### How it works

Testing with `gpt-image-2.5-sunburst` shows that it treats the mask as a prompt, not as a hard boundary:

- If the prompt describes the entire character, the whole image is redrawn. Inpainting therefore sends only the content you selected.
- Selecting **Outfit** replaces the entire outfit, even if you painted only the skirt. To change just a small area, specify that in **Additional instructions**, for example, “Replace it only with a white tiered mini skirt.”
- The face, hairstyle, and pose are usually preserved when the prompt describes only the outfit.

### Upload a mask

You can also select **Mask** or **Markup** under **Advanced image settings → Local editing (optional)** and upload a transparent PNG with the same dimensions as the first reference image. You must also select **What to redraw** when uploading a mask. Uploading and painting replace each other.

A painted mask stays only on the current page and is sent to the selected image API with the generation job. Replacing the first reference image automatically cancels the mask.
