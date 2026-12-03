# Privacy and Security

See the full terms in the in-app [Privacy](https://yatsukirenka.github.io/MoonlightTheater/privacy.html) and [Terms](https://yatsukirenka.github.io/MoonlightTheater/terms.html). This page summarizes the key points.

## Where data is stored

| Data | Location |
| --- | --- |
| Characters, prompt history, Library changes, preferences | Browser `localStorage` |
| Image history, image-generation jobs | Browser `IndexedDB` |
| API settings and API keys | Browser `localStorage`, in plaintext |
| Google Drive access token | Current tab’s `sessionStorage`, cleared when the tab is closed, authorization expires (after about 1 hour), or you disconnect |
| Gemini (Google OAuth) access token | Current page memory only. Reauthorization is required after a refresh |
| Images processed on the Tools page | Processed in this device’s memory and GPU only, never uploaded; stored in image history only when you choose “Save to history” |
| Cloud gallery key (optional) | Stored in `IndexedDB` when “Remember gallery passphrase on this device” is selected. Derived from the passphrase and non-exportable. The passphrase itself is never stored |
| Cloud gallery, full backup | Your own Google Drive, encrypted in the browser before upload |

Moonlight Theater hosting only serves static files. It has no backend and cannot receive any of your data.

## What is sent, and to whom

| Action | Data sent | Recipient |
| --- | --- | --- |
| Image generation | Prompt, reference images, mask, image settings, key | Image API you select |
| AI Autofill | Resized image, description, list of Library entries, key | Design API you select |
| Verify API | Key | The API’s model-list URL |
| Drive backup and cloud gallery | Encrypted data | Google Drive |

No data is sent anywhere else.

## Same-origin sharing

The GitHub Pages project site `https://yatsukirenka.github.io/MoonlightTheater/` shares the origin `https://yatsukirenka.github.io` with other default-domain Pages sites under the same account. Browsers partition storage by origin, so scripts on other sites with the same origin can read this site’s `localStorage` (including plaintext API keys) and `IndexedDB`, and can use the remembered cloud gallery key (but cannot export it). The Drive access token is in `sessionStorage`, and only same-origin pages in the same tab can read it. For a self-hosted site, a separate domain is recommended.

To use code you have verified yourself, run the app locally as described in [[Development and Deployment]].

## Content Security Policy

The policy in `index.html` allows only the exact address `https://accounts.google.com/gsi/client` in `script-src`, as an additional source for Google sign-in. The app requests this script only after you click Google Drive sign-in or authorize Gemini Google OAuth. `privacy.html` and `terms.html` allow only same-origin scripts. There are no inline scripts or inline event handlers.
