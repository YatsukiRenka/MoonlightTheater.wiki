# Reference Images and Inpainting

## References

Select an image API and model in the drawer, then use **Add reference images** under **References**, just below the **Generate** row. On a computer, you can also paste an image while the drawer is open or drop it onto **References**. Reference images stay in the list until you remove them. Supported formats, file sizes and the number of images depend on the model. See [[Image Generation]] for the limits by provider. Some models require at least one reference, and others disable the picker.

**Draw the character in the reference image** (shown when references are present, on by default) adds “Draw the character shown in the reference image; her appearance follows the reference. The text below only adds the outfit, pose and art style.” before the prompt. Turn it off when an image is there as a style or clothing reference.

This sentence belongs to that image generation job. It is included in history, retries, and **Copy prompt** in the viewer. The prompt in Studio stays unchanged.

Reference images work without a mask. NovelAI uses a single reference as the starting image for img2img and shows **Image-to-image strength** when the image is attached.

## Inpainting

To redraw part of an image, add it as the first reference. The drawer offers mask editing for OpenAI Images and for a **Custom endpoint** using the OpenAI Images protocol with a working edits endpoint. Other protocols hide the editing controls.

1. Click **Paint an edit area** on the reference image row.
2. Use your finger or mouse to paint the area you want to change. Tools include a brush, eraser, five brush sizes, undo for one stroke, and clear.
3. Under **What to redraw**, choose the settings to include, for example, only **Outfit**, or enter **Additional instructions**. You can also do both.
4. Click **Done**, then **Generate**.

With a mask active, the job prompt asks the model to repaint the masked area and preserve the rest. It includes only the selected settings and your additional instructions. **Draw the character in the reference image** is disabled while the mask is active. You need at least one setting or a written instruction to generate.

### How it works

How closely the model follows the mask varies. Selecting **Outfit** describes the whole outfit, so the model may replace more than the painted skirt. To change just the skirt, leave **Outfit** unselected and describe the change under **Additional instructions**, for example, “Replace only the skirt with a white tiered mini skirt.”

### Upload a mask

Under **Advanced image settings → Local editing (optional)**, choose **Mask** and upload a transparent PNG under 4 MiB with the same dimensions as the first reference. Then set **What to redraw**. Painting a mask and uploading one replace each other. The drawer also offers **Markup** on the GPT Image 2.5 and 2.6 Sunburst/Flare models. That option accepts a marked-up transparent PNG with the same size limits and uses the regular prompt.

A painted mask stays only on the current page and is sent to the selected image API with the generation job. Removing or replacing the first reference image clears the mask.
