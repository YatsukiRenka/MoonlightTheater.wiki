# Privacy and Security

See the full terms in the in-app [Privacy](https://yatsukirenka.github.io/MoonlightTheater/privacy.html) and [Terms](https://yatsukirenka.github.io/MoonlightTheater/terms.html). This page summarizes the key points.

## Where data is stored

| Data | Location |
| --- | --- |
| Characters, prompt history, Library changes, preferences | Browser `localStorage` |
| Image history, image-generation jobs | Browser `IndexedDB` |
| API settings and API keys | Browser `localStorage`, in plaintext |
| Google Drive access token | Current tab’s `sessionStorage`. Closing the tab or disconnecting ends the session. Without “Keep me signed in”, authorization ends when the token expires (about 1 hour). With the option enabled, an expired token may remain while renewal is pending. If renewal ultimately fails, the session is cleared |
| Gemini (Google OAuth) access token | Current page memory only. Reauthorization is required after a refresh |
| Images processed on the Tools page | Processed in this device’s memory and GPU only, never uploaded; stored in image history only when you choose “Save to history” |
| Cloud gallery key (optional) | Stored in `IndexedDB` when “Remember gallery passphrase on this device” is selected. Derived from the passphrase and non-exportable. The passphrase itself is never stored |
| Cloud gallery, full backup | Your own Google Drive, encrypted in the browser before upload |
| Visit statistics and Drive renewal preferences | Browser `localStorage`. `moonlight-analytics-v1` records whether statistics are enabled. `moonlight-history-drive-keep` is present when renewal is enabled |

Moonlight Theater has no app backend. GitHub Pages serves the static files and receives ordinary web request information, including IP addresses and any User-Agent header your browser sends. See [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## What is sent, and to whom

| Action | Data sent | Recipient |
| --- | --- | --- |
| Image generation | Prompt, generation settings, any reference images and editing materials you supply, and the applicable API key or Google OAuth access token | Image API you select |
| AI Autofill | Resized image, optional description, list of Library entries, and applicable credentials | Design API you select |
| Verify an API connection | Applicable credentials, when the connection supports verification | The API you configure |
| Drive backup and cloud gallery | Encrypted data and the Drive access token. Passphrases stay on the device | Google Drive |
| Anonymous page statistics | Page visit data described below | GoatCounter |

Image API destinations include OpenAI, Google Gemini API, Google Vertex AI, xAI, MiniMax, Volcengine Ark Seedream, Alibaba Cloud Model Studio, NovelAI, and any custom gateway you configure. If an API returns an image URL, the browser requests it directly without cookies or a referrer. Alibaba Cloud Model Studio may return links to its regional object storage. See the [site’s privacy policy](https://yatsukirenka.github.io/MoonlightTheater/privacy.html) for the full hostname list.

## Anonymous page statistics

GoatCounter counts in-app page views. The request contains the app page path, a fixed English page name, and screen width. The first counted view after each page load also sends the referring site’s origin and path when available, with an empty value for missing, invalid, or same-origin referrers. An automation flag is included if the browser identifies itself as automated. The request also carries a random value and standard request information such as your IP address and browser User-Agent. It never sends URL fragments or query strings from the app or referrer, prompts, images, API keys, or share-link contents.

GoatCounter uses the IP address to determine the country. It keeps the site, IP address, and User-Agent only in memory for up to eight hours to recognize unique visits with a random ID. GoatCounter keeps only the browser and operating-system names and versions from the User-Agent. Stored counts are aggregated by hour, path, browser, operating system, country, language, screen width, and referrer. The tracker sets no cookies and saves no visit data in the browser. GoatCounter does not share the data with third parties. Hetzner hosts it in Finland and Germany, and the service operates from Ireland. See [GoatCounter’s privacy policy](https://www.goatcounter.com/help/privacy).

Statistics are on by default. To turn them off, clear “Send anonymous visit statistics” under “Settings → Visit statistics”. When the browser signals Global Privacy Control (GPC) or Do Not Track (DNT), the checkbox is disabled and no visits are sent. Statistics are also suppressed for local files, localhost, common private IP addresses, and pages embedded in frames.

## Same-origin sharing

The GitHub Pages project site `https://yatsukirenka.github.io/MoonlightTheater/` shares the origin `https://yatsukirenka.github.io` with other default-domain Pages sites under the same account. Browsers partition storage by origin, so scripts on other sites with the same origin can read this site’s `localStorage` (including plaintext API keys) and `IndexedDB`, and can use the remembered cloud gallery key (but cannot export it). The Drive access token is in `sessionStorage`, and only same-origin pages in the same tab can read it. For a self-hosted site, a separate domain is recommended.

To use code you have verified yourself, run the app locally as described in [[Development and Deployment]].

## Content Security Policy

The policy in `index.html` allows same-origin scripts and the exact address `https://accounts.google.com/gsi/client` for Google sign-in. The app requests this script when you start Google Drive sign-in or Gemini Google OAuth authorization. With “Keep me signed in” enabled, it can also load the script to renew Drive authorization before the token expires or when restoring an expired session. `privacy.html` and `terms.html` allow only same-origin scripts. There are no inline scripts or inline event handlers.
