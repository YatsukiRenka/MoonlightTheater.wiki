# Image Generation

Generate images directly on the page. You need your own API and key. Requests are sent directly from the browser to the selected provider. Moonlight Theater's hosted service provides static files only.

## Get started

1. Generate a prompt in Studio.
2. Click **Images** at the lower right of the prompt, or click « at the right edge of Studio to open the image drawer.
3. The first time you use it, click **Add API connection**, choose an API type, enter an API Key or OAuth settings, and click **Verify and load models**. Choose a default model and save. You can also manage APIs under **Settings → Image API**.
4. Click **Generate**.

The drawer is 30% of the page width by default. Drag the handle on its left edge to resize it from 30% to 60%. Click the toggle again or press Esc to close it.

## Job queue

- Clicking **Generate** adds the current prompt, API, model, and settings to the queue. Editing the prompt or drawing a new character afterward does not change jobs already in the queue.
- Each API runs one job at a time by default. You can change this to 1–4 in the API editor.
- You can cancel queued and running jobs. You can retry failed or canceled jobs, as well as jobs interrupted by a page refresh. Requests already sent may still incur charges.

## Settings

The first row contains the API, model, size and orientation, and number of images. References are below it (see [[Reference Images and Inpainting]]). **Advanced image settings** vary by selected model and include quality, output format, background, moderation, streaming preview, and other options. You can also save, apply, rename, and delete presets.

When you switch models, settings supported by the new model carry over, and the app indicates which values were adjusted.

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

Results and history show the request duration, the provider-reported total token count, and costs. The app displays the actual charge returned by the API when available, otherwise it estimates the charge from the model's unit price. When usage or unit pricing is unavailable, the app says so directly.

## API types

### Official APIs

| Setting | Model list |
| --- | --- |
| OpenAI · API Key | GPT Image models returned by the OpenAI Models API |
| Gemini · API Key | Gemini image generation models returned by the Gemini Developer API |

Verification calls the provider's model-list endpoint. Success means the API accepted the credentials and returned models. Actual image generation still depends on model access, billing, and quota.

### Gemini Google OAuth (Vertex AI)

1. Enable the Vertex AI API (`aiplatform.googleapis.com`) in your Google Cloud project and configure billing. Grant the signed-in account **Vertex AI User** (`roles/aiplatform.user`) or equivalent permissions.
2. Configure the OAuth consent screen and create an OAuth client of type **Web application**. When adding the **Gemini · Google OAuth** resource, copy the current site's origin and add it to the client's **Authorized JavaScript origin**. If the consent screen is in testing mode, add the signed-in account as a test user.
3. In that same resource, enter the project ID or number and Client ID. Click **Authorize and load models**, choose a model, and save.

### Custom APIs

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
