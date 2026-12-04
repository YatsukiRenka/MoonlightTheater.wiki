# AI Autofill

Give the model an image, a one-sentence description, or both, and let it fill out the character settings table for you.

## Set up: Design API

AI Autofill uses the API under “Settings → Design API”, managed separately from the image API.

- Choose OpenAI, Gemini, or a custom endpoint with a compatible format.
- For an API that lists models, enter the key and any required endpoint details. The editor verifies the connection automatically when you finish editing the fields. You can also click “Verify and load models”. Choose a default assistant model to save the connection automatically, then click “Done” to close the editor.
- When adding an official OpenAI or Gemini Design API, you can select “Reuse an image API key” to avoid entering it again. After saving, each API manages its key separately.
- For a custom endpoint, enter the full chat request URL, such as `https://gateway.example/v1/chat/completions` or `https://gateway.example/v1beta/models/{model}:generateContent`. If there is no model-list URL, enter the model ID directly.

Image input requires a chat model that supports images.

## Use

1. In “Studio”, click “AI Autofill” beside “Generation rules”.
2. Choose an API and assistant model. The default is the model saved for that API.
3. Choose an image, write a short description, or provide both. If they conflict, the description takes precedence.
4. Click “Fill” and review the results. Each row has one value, identified as a Library entry or custom text.
5. Click “Apply”. Filled rows are locked. Rows you had already locked remain unchanged, and the other rows are drawn as usual. The entire operation counts as one undo step.

If you select “Also use as a reference image” and apply the result, the original image is added to the reference-image list in the image-generation drawer.

## Rules

- The model can choose only existing library entries or provide custom text (up to 12 characters, with English and Japanese versions). The request constrains output with a structured format, so nonexistent entries cannot be selected.
- Rows that are neither visible nor mentioned are left blank. The model does not guess.
- Hair and eye colors are always custom text.
- Viewpoint, action, and background are not filled in because they are not character features.
- If a result violates library rules or conflicts with a locked row, the model’s value is discarded and the result explains why.

## Data sent

The browser resizes the image so its longest side is 1024 pixels, then converts it to JPEG. It does not send the original image. The browser sends this image, the description, and the list of library entries to the selected Design API. The list includes entries you added to the library. Values entered manually for an individual character are not sent.
