# Image Generation

Generate images directly on the page. You need your own API and key. Requests are sent directly from the browser to the selected provider. Moonlight Theater's hosted service provides static files only.

## Get started

1. Generate a prompt in Studio.
2. Click **Images** at the lower right of the prompt, or click « at the right edge of Studio to open the image drawer.
3. The first time, click **Add API connection**, choose a provider, and enter its credentials. The editor verifies and saves complete settings automatically. For Google OAuth, click **Authorize and load models**. Choose a default model and click **Done** when finished. Seedream lets you choose or enter a model without verifying the key first. You can also manage connections under **Settings → Image API**.
4. Click **Generate**.

On desktop (960 px and wider), drag the drawer's left edge to resize it from 24% to 60% of the window width. The default is 30%. In the unpinned drawer, pressing Esc or clicking outside closes it. **Pin image drawer** keeps it open while you work in Studio. Outside clicks reach the page as usual, and Esc can still close controls and dialogs without closing the drawer. You can close the drawer explicitly with its edge handle or opening toggle. If it was open and pinned, it reopens when you return to Studio or reload the page. An explicit close keeps the pin preference but leaves the drawer closed.

On a phone, Studio opens on the character design view, including after a reload or history restore. Choose **View prompt** if the character already has a prompt, or **Generate** to create one. The drawer pin is desktop-only.

## Job queue

- Clicking **Generate** adds the current prompt, API, model, and settings to the queue. Editing the prompt or drawing a new character afterward does not change jobs already in the queue.
- Each API runs one job at a time by default. You can change this to 1–4 in the API editor.
- You can cancel queued and running jobs. You can retry failed or canceled jobs, as well as jobs interrupted by a page refresh. Requests already sent may still incur charges.

## Settings

The first row contains the API, model, size and orientation, and number of images. References are below it (see [[Reference Images and Inpainting]]). **Advanced image settings** vary by selected model and include quality, output format, background, moderation, streaming preview, and other options. You can also save, apply, rename, and delete presets.

When you switch models, settings supported by the new model carry over, and the app indicates which values were adjusted. With no saved size or framing requirement, MiniMax, Seedream, and DashScope default to a portrait 2:3 ratio because they have no automatic ratio. OpenAI, Gemini, and xAI default to the model's choice, and NovelAI defaults to a portrait size of 832 × 1216. A framing requirement can adjust the size when you switch presentations, and you can change it again afterward.

When a model offers **Background → Transparent**, the drawer shows which background sentence will be omitted from the request if the Studio prompt contains exactly one intact copy of it. Prompts with no background sentence, rewritten or duplicated background sentences, and non-transparent requests are sent without this adjustment. The Studio text and prompt history stay as they were. The image job and image history keep the prompt actually sent. Redraws using a mask have their own prompt, and retries reuse the stored prompt.

| Model | Differences in settings |
| --- | --- |
| GPT Image 2.6 Sunburst / Flare | Supports complexity, custom resolutions, and `xhigh` and `max`. SVG or GIF output is available depending on project permissions. |
| GPT Image 2.5 Sunburst / Flare | Supports custom resolutions, `xhigh`, `max`, and annotations on reference images. |
| GPT Image 2 | Supports custom resolutions. The highest quality is `high`; transparent backgrounds are a provider preview feature. |
| GPT Image 1.5 / 1 Mini | Supports fixed sizes and `low`, `medium`, and `high`. GPT Image 1.5 lets you choose reference image fidelity. |
| Nano Banana 2.1 | Supports 1K, 2K, and 4K. Thinking levels are Minimal, Medium, and High. Supports web and image search assistance. |
| Nano Banana 2 | Supports 512, 1K, 2K, and 4K. Thinking levels are Minimal and High. Supports web and image search assistance. |
| Nano Banana 2 Lite | Supports 1K and thinking levels Minimal and High. |
| Nano Banana Pro | Supports 1K, 2K, and 4K. The model thinks automatically and can use web search assistance. |
| Nano Banana | Fixed output resolution; common aspect ratios supported. |

OpenAI static images support JPEG/WebP compression and can display up to three streaming previews. Gemini multi-image jobs and OpenAI multi-image jobs with streaming preview enabled use separate requests, each billed separately.

References: [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation) · [Gemini image generation guide](https://ai.google.dev/gemini-api/docs/image-generation) · [Vertex AI image generation guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/image-generation)

## Results

Multiple image results are stacked as cards. Click a card to open an enlarged preview. The viewer shows the prompt (with a copy button next to the title), image details, rating, and options to download the original or delete the image. Use the left and right buttons, the keyboard arrow keys, or horizontal swipes on a phone to move between images.

Use **Share** in the viewer to copy a character link or, when supported by your browser, share or copy the image itself. A character link asks before importing and never generates an image. See [[User Guide]] for what each option includes.

Results and history show the request duration, the provider-reported total token count, and costs. The app displays the actual charge returned by the API when available, otherwise it estimates the charge from the model's unit price. When usage or unit pricing is unavailable, the app says so directly.

## API types

### Official APIs

| Setting | Model list |
| --- | --- |
| OpenAI · API Key | GPT Image models returned by the OpenAI Models API |
| Gemini · API Key | Gemini image generation models returned by the Gemini Developer API |

Verification for these APIs calls the provider's model-list endpoint. Success means the API accepted the credentials and returned models. Actual image generation still depends on model access, billing, and quota.

### Gemini Google OAuth (Vertex AI)

1. Enable the Vertex AI API (`aiplatform.googleapis.com`) in your Google Cloud project and configure billing. Grant the signed-in account **Vertex AI User** (`roles/aiplatform.user`) or equivalent permissions.
2. Configure the OAuth consent screen and create an OAuth client of type **Web application**. When adding the **Gemini · Google OAuth** resource, copy the current site's origin and add it to the client's **Authorized JavaScript origin**. If the consent screen is in testing mode, add the signed-in account as a test user.
3. In that same resource, enter the project ID or number and Client ID. Click **Authorize and load models**, choose a model, and click **Done** after the editor saves the connection.

### xAI (Grok Imagine)

The API key check loads the available Grok Imagine image models. Choose 1K or 2K and 1–10 images. The aspect ratio defaults to the model's choice. You can also choose 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3, 2:1, 1:2, 19.5:9, 9:19.5, 20:9, or 9:20. Grok Imagine 2.0 also offers 21:9 and 5:2 and lets you choose automatic, low, or medium quality.

Grok Imagine 2.0 accepts up to five reference images. Other Grok Imagine models accept one. Use PNG, JPEG, or WebP, up to 49 MiB per image and 96 MiB in total.

### MiniMax

Choose **International site** or **China site** and use an API key for that site. Verification lists supported image models or offers `image-01` and `image-01-live` if the list has no image models. Choose an aspect ratio of 1:1, 16:9, 4:3, 3:2, 2:3, 3:4, 9:16, or 21:9, and 1–9 images. Prompt optimization is off by default.

The final prompt can contain up to 1,500 characters. You can attach one character reference in PNG or JPEG, under 10 MB.

### Volcengine Seedream (experimental)

Enter your API key and choose Seedream 5.5, 5.0 Pro, 5.0 Flash, or 4.0 from the list, or enter another model or endpoint ID (`ep-…`). The browser cannot verify the key in advance. You can find out whether the connection works on the first image generation. The browser may block the response, including when the key is invalid. An OpenAI-compatible relay can be used as a custom API.

Choose 1:1, 4:3, 3:4, 3:2, 2:3, 16:9, or 9:16 at 1K or 2K. Seedream 4.0 also offers 4K. Seedream 5.5 and 5.0 let you choose the model default, PNG, or JPEG output. Choose 1–4 images. Each image uses a separate request. Seedream 4.0 accepts up to 14 references. Other models accept up to 10. Use PNG, JPEG, or WebP, up to 10 MB each.

### Alibaba Cloud Model Studio (DashScope)

Choose **Beijing** or **Singapore** and use a key for that region. Verification loads supported models or uses the built-in list if the API returns none that the app supports. The app fetches each result image from its storage URL. The browser may be unable to read some URLs, especially from Singapore. In that case, try a Beijing key.

Choose 1:1, 4:3, 3:4, 3:2, 2:3, 16:9, or 9:16 at 1K or 2K. Prompt expansion is off by default. References can be PNG, JPEG, or WebP, up to 10 MB each.

| Model | Response | Images | References |
| --- | --- | --- | --- |
| Qwen-Image 2.0 / 2.0 Pro | Synchronous | 1–6 | Up to 3 |
| Qwen-Image 3.0 / 3.0 Pro | Task-based | 1–6 | Up to 3 |
| Qwen-Image-Max | Synchronous | 1–4 | None |
| Qwen-Image-Edit-Plus / Edit-Max | Synchronous | 1–4 | 1–3 required |
| Wan 2.7 Image / Image Pro | Task-based | 1–4 | Up to 9 |
| Z-Image-Turbo | Synchronous | 1 | None |

For task-based models, the app checks for completion and asks the provider to cancel if you cancel the running job. Z-Image-Turbo accepts up to 800 prompt characters. Wan 2.7 Image and Image Pro accept up to 5,000 each.

### NovelAI

Use a persistent API token. The app checks it against the subscription endpoint and offers V4.5 Full and Curated, and V5 Full, Full Medium, and Curated. NovelAI works best with English prompts. When using another language, switch the page to English before generating the prompt.

The defaults fit the Opus subscription's free allowance. They produce one image at 832 × 1216 with 28 steps (14 on V5 Full Medium). The other sizes in that allowance are 1216 × 832 and 1024 × 1024. The larger presets, 1024 × 1536, 1536 × 1024, 1472 × 1472, 1088 × 1920, and 1920 × 1088, are marked as costing Anlas. Your subscription and the options you choose determine the charge.

- Choose 1–4 images, 1–50 steps, guidance 0–10 (default 5 on V4.5 and 7 on V5), a sampler (default `k_euler_ancestral`), and a negative prompt preset (default Heavy). The negative prompt presets are Heavy, Light, Human focus, and None, with Furry focus also available on V4.5 Full and V5. V5 Full Medium fixes steps, sampler, and negative prompt preset at its defaults.
- Quality tags are on by default in V4.5. In V5, choose Standard (default), Light, or None.
- One PNG, JPEG, or WebP reference, up to 10 MB, is used for img2img. The browser resizes it to the selected output dimensions and converts it to PNG. The converted file must also fit within 10 MB. **Image-to-image strength** ranges from 0.01 to 0.99 (default 0.7).

### Testing and limits

The xAI, MiniMax, Seedream, DashScope, and NovelAI integrations use public documentation and open-source clients as references. The maintainer has no keys for these services and tested image generation only against simulated endpoints. Please report problems in [Issues](https://github.com/YatsukiRenka/MoonlightTheater/issues).

These providers do not offer mask editing here. The character limits above apply to the final text sent to MiniMax, Z-Image-Turbo, and Wan 2.7 Image / Image Pro. All models are also subject to the app's general limit of 16,000 UTF-16 code units. Providers may apply their own limits.

### Custom APIs

Tencent Hunyuan, Kling, and similar services can be connected only through an OpenAI-compatible relay. Select **Custom endpoint** and use the relay's image generation URL.

| Setting | Configuration |
| --- | --- |
| Endpoint URL | An external HTTPS URL or an HTTP URL on the local loopback interface. OpenAI format, for example, `https://gateway.example/v1/images/generations`; Gemini format, for example, `https://gateway.example/v1beta/models/{model}:generateContent`. |
| Protocol | OpenAI Images accepts `data[].b64_json` or `data[].url`. Gemini accepts `candidates[].content.parts[].inlineData`. |
| Gateway API key | Optional. OpenAI format uses Bearer authentication. Gemini format uses `x-goog-api-key`. |
| Models URL | Optional. Derived from the standard image generation endpoint by default. For other paths, enter a GET endpoint on the same origin as the image generation endpoint. |
| Edits URL (optional) | Optional for OpenAI-compatible APIs. By default, `/images/edits` is derived from `/images/generations`. |

A custom gateway must allow the current site to make browser CORS requests to the image generation and model-list endpoints. If you enter a gateway key, the model-list endpoint must reject anonymous requests so the key can be verified. Image URLs returned by the gateway must use HTTPS, and the image server must allow the browser to read them.

A gateway can provide `currency` and a pricing unit (`per_image`, `per_token`, or `per_million_tokens`) in a model record's `pricing` field to display charges.

The interface and preview interactions were informed by [AI Image Workbench](https://github.com/zengliny/ai-image-workbench), [LibreChat](https://github.com/LibreChat-AI/docs/blob/main/content/docs/features/image_gen.mdx), and [Image Studio](https://github.com/koppkvn/image-gen-open-source).
