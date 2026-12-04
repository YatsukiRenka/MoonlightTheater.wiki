# History and Backup

## History

The “History” page has “Prompts” and “Images” tabs. You can search and filter by rating.

- **Prompts**: Each time you click “Generate”, one record is saved. You can restore a character, edit the text, and rate the record. Generating after a restore uses the current Library.
- **Images**: Each image-generation task is saved as a group, with its images, prompt, model, elapsed time, usage, and cost.

By default, the app keeps the latest 100 prompt records and 30 image batches, with 64 MB of image storage. Change these limits under “Settings → Storage & Backup”. Set the record or batch limit to 0 to disable the corresponding history.

## Deletion

- You can delete prompt records and entire image batches. Use the delete action on each row of the History page, in the masonry view in the Images drawer, or in the viewer.
- Before deletion, a confirmation states the number of items. The deletion itself cannot be undone.
- Images can only be deleted as a whole batch. You cannot delete just one image from a batch.
- Deleting a prompt record does not also delete its generated images or change their ratings.
- Image ratings are not cleared when images are deleted. Ratings remain if records are restored from the cloud or a backup.
- Use “Cancel” for a task in progress. Delete it only after it completes or fails.

**Deletion only affects data in this browser.** The app does not send any delete requests to Google Drive when you delete records:

- If an image has a cloud copy, deleting it leaves the cloud copy intact. The image batch is hidden on this device and will not return through sync.
- To bring those images back, use “Settings → Storage & Backup → Restore locally deleted image records from the cloud”.
- To clear the cloud, use “Settings → Manage apps” in Google Drive.
- Exported history backup files are unaffected. Importing a backup that contains deleted records restores them.

## Batch management

Each tab on the History page has “Manage”:

- Select records. Shift-click to select a range. “Select all” applies to the current search and filter results.
- “Delete selected”.
- You can rate prompt records or clear their ratings in batches.
- Press Esc or click “Done” to exit.

### Download images

In “History → Images → Manage”, select the batches you want and click “Download selected”. One image downloads as its own file. A selection of two or more images is packed as `moonlight-images-YYYYMMDD-HHMMSS.zip`, using the local download time. Entries follow the order on screen, newest batch first, with images in their original order within each batch.

Each entry is named `moonlight-YYYYMMDD-HHMMSS-<seed>-<frame>.<ext>`. The name uses the batch’s local time, a filename-safe seed, the image’s position starting at 1, and the original format’s extension. Duplicate names get `-2`, `-3`, and so on before the extension. Each ZIP stays under 2 GiB including headers and contains up to 65,000 entries. Larger selections download as separate ZIP files ending in `-part1.zip`, `-part2.zip`, and so on.

For images stored in Drive, connect Drive and unlock the Cloud gallery to include their originals. Unavailable originals are skipped and reported. While packing, the button shows progress. Click “Cancel” to stop before any file downloads and keep your selection.

## Export and import

- **Export history**: Creates a plaintext `.mlhistory` file containing prompts, associated materials, and local images. For images stored only in the cloud, it exports the previews kept on this device and Drive file references.
- **Import history**: Merges the backup into the current device. For records with the same ID, the local version is kept. The result is subject to the local retention limits.

## Google Drive

Under “Settings → Storage & Backup”, click “Sign in with Google” and authorize access. The authorization scope is `drive.appdata` (the app-specific hidden directory).

- The access token is stored in the current tab’s `sessionStorage`. Refreshing the page preserves the session. Closing the tab or clicking “Disconnect” clears it.
- A Google Drive access token lasts about 1 hour. With the default settings, click “Sign in with Google” again after authorization expires.
- With “Keep me signed in” enabled under “Google Drive backup”, the open page requests a new token for the same account about 5 minutes before expiry. A Google window may briefly appear. If the browser blocks it or the tab was hidden, the app can retry when you return to the page. If the app is waiting for renewal, click or tap the page to try again. Cloud operations pause once the old token expires.
- If the retry fails or the original Drive account cannot be verified, sign in again. A renewal is accepted only for the same Drive account. Signing out of Google or revoking the grant also requires signing in again.
- To change accounts while connected, click “Switch Google account”. Closing the sign-in window before finishing does not affect the current connection.

### Full backup

Data is encrypted in the browser before upload. Each backup creates a separate version that can restore prompts and local image records. Restoring requires that backup’s passphrase. On another device, sign in to the same Google account, select a backup, and enter its passphrase to merge and restore it. Image-generation keys, OAuth tokens, and API settings are not included in backups.

The Drive backup list shows the newest backups first, with each backup’s local date, time and size, the total size, and a “Latest” tag on the newest backup. Use “Refresh” to reload it. Select one backup for “Merge restore”, or select one or more and choose “Delete selected”. Confirm permanent deletion in the dialog. Google Drive has no trash for these app-specific backup files. This leaves the Cloud gallery and local history intact.

### Cloud gallery

- After connecting to Drive, unlock “Cloud gallery”. Use the same gallery passphrase on all devices.
- Renewing authorization in the same tab keeps the gallery unlocked. After refreshing the page, you must enter the passphrase again unless “Remember gallery passphrase on this device” is selected.
- When selected, the device stores in `IndexedDB` a non-exportable key derived from the passphrase, not the passphrase itself. After a page refresh, the gallery unlocks automatically as long as authorization is valid. The key is deleted when you click “Lock gallery” or “Disconnect”.
- Automatic sync is off by default. You can set it to run every 1 to 1440 minutes (15 minutes by default). The page must stay open and authorization must remain valid.
- Use “Sync now” in the Cloud gallery settings to run a sync by hand. When automatic sync is enabled, the same button appears in “History → Images”. Drive must be connected and the gallery unlocked. Wait for any pending authorization renewal first. Manual sync waits for queued uploads before merging cloud records, then shows the result.
- Sync downloads record details and previews with a longest edge of 1280 pixels, which the gallery and the viewer show directly. Click “View original” or “Download original” to retrieve the original file. Thumbnails of 320 pixels synced earlier are replaced by previews in later syncs as local space allows, and the sync result says how many were replaced.
- Loaded previews and originals remain in memory while the gallery is unlocked (48 MiB for previews and 96 MiB for originals). If a limit is exceeded, the least recently viewed items are cleared first. Reopening cached previews and originals does not download them again.
- “Size” in the preview shows the original dimensions returned by the image-generation API. For older images without recorded dimensions, the dimensions appear only after you click “View original”.
- With automatic sync enabled, new images are first saved as originals, then encrypted and uploaded in the background. If upload fails, the original remains on this device. The local original is replaced only after each batch of cloud originals passes the integrity check.
- “Replace local originals with previews” frees space on this device for existing records.
- Sync does not remove originals that exist only on this device.

### Site maintainer configuration

Enable the Drive API in Google Cloud, configure the OAuth consent screen, and create a **Web application** client. Add the site origin to “Authorized JavaScript origin” (`https://yatsukirenka.github.io` for GitHub Pages). Store the public Client ID as the repository Actions variable `MOONLIGHT_DRIVE_CLIENT_ID`, or provide this environment variable when running `npm run build`.

For a self-hosted site, or to keep accessing data backed up with a personal OAuth client used previously, select the original client under “Advanced sign-in”. Drive backups are tied to the OAuth app that was first authorized.
