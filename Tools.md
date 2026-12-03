# Tools

The Tools page sits before Settings. The tool list is on the left and the selected tool on the right. There is one tool today: Denoise.

## Denoise

Denoise removes the fish-scale texture, fragmented detail and fragmented shading that GPT image models leave in anime and TV-anime style pictures, without redrawing them. It works in two steps: the image is scaled down by the downscale ratio and brought back to its original size with the Real-ESRGAN anime model; then L0 smoothing (λ) flattens the small ripples inside colour areas while lines and colour edges stay as they are.

### Use

1. Choose an image: click “Import image”, or on a computer drop or paste an image; you can also click “Choose from image history”. A history image is loaded at its original resolution; a cloud image needs the Cloud gallery unlocked in Settings → Storage & Backup first.
2. Choose a processing strength. Open “Fine-tune” to change the downscale ratio and smoothing strength separately.
3. Click “Start”. Choosing an image or a preset never starts a run; you can cancel while it runs.
4. Drag the divider in the picture to compare, or switch to “Original” or “Result”; “Actual size” shows the result at 1:1.
5. “Download PNG” saves the result at the source size and keeps transparency. “Use as reference image” puts the result in the image drawer. For an image from the history, “Save to history” creates a new image record with the source’s prompt, cast and Nº, a denoise tag, and the preset shown in the viewer. The source record is unchanged, and the new record is uploaded to the Cloud gallery as usual when automatic sync is on.

### Presets

| Preset | Downscale ratio | Smoothing λ |
| --- | --- | --- |
| Gentle | 80% | 0.0006 |
| Recommended (default) | 60% | 0.001 |
| Strong | 45% | 0.0018 |

### Requirements and limits

- A browser with WebGPU: current Chrome and Edge on computers work. Some Android phones can run it, but much more slowly. Without WebGPU, Start is unavailable and a notice explains why.
- The first Start downloads the model (about 18 MB) and the runtime (about 26 MB); later runs read them from the browser cache. Opening the Tools page alone downloads neither.
- Each side 16 to 16384 pixels, at most 16,777,216 pixels in total.
- Everything is processed on your device; images are not uploaded. Leaving the Tools page releases the GPU memory.

## Acknowledgements

- The method comes from [gpt-anime-denoise](https://github.com/CXP-2024/gpt-anime-denoise) by CXP-2024 (Bilibili: [hihihihi202](https://space.bilibili.com/3546568969947566)).
- The browser implementation is adapted from [GPT-anime-denoise-web](https://github.com/hhxki/GPT-anime-denoise-web), the WebGPU port by [@hhxki](https://github.com/hhxki).
- Super-resolution model [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (Xintao Wang et al., BSD-3-Clause); inference engine ONNX Runtime Web (Microsoft, MIT).

The first two are MIT licensed. Third-party files and licences are in the repository’s `vendor/` directory. If you publish work made with denoised results, the original author asks you to credit gpt-anime-denoise and hihihihi202.
