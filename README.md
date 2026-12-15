# My Leonida Journal

## Put it online (GitHub Pages)
1. On github.com create a repository, for example `leonida-journal` (Public, unless your plan allows Pages on private ones).
2. **Add file > Upload files**: drag in everything inside this folder, including the `vendor` and `icons` folders. `index.html` must be at the top level. Commit.
3. **Settings > Pages > Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. After a few minutes open `https://YOUR-NAME.github.io/leonida-journal/`.

Your pins are not part of these files. They stay on your device.

## Install on Android
Open that address in Chrome, wait for the map, then tap **⋮ > Add to Home screen > Install** (or **Install app**). Open it once from the new icon while online.

## Move your current pins
In your old version: **Settings > Export backup**. In the installed app: **☰ > Settings > Import backup**, then **Replace** and confirm.

## Back up
**☰ > Settings > Export backup** creates `leonida-journal-backup.json`. It is normally saved in Downloads; move it anywhere with the Files app. Copy it to your PC by USB or cloud drive; it opens in any text editor (don't edit it). Android may name later copies `(1)`, `(2)`: use the newest (see `exportedAt` near the top).

## Restore
**Settings > Import backup**, pick the file, check the summary. **Merge** adds only pins you don't have. **Replace** makes pins and settings match the file (and the profile, if the file has one).

## Updating the app later
Upload the changed files **and** raise the version in `sw.js` (`v1` to `v2`). Fully close the app and reopen it (sometimes twice). Keep the same address: a different one starts with an empty journal.

## Photos
If the app feels slow, use **Settings > Shrink saved photos** (export a backup first). New photos are already saved smaller.

## Limits
- The map needs internet. A local `.pmtiles` file works offline but must be chosen again after each launch.
- Clearing Chrome's site data, or losing the phone, deletes the journal. Export often.
- No automatic sync between devices and no automatic file backup.
- Hundreds of photos make saving and exporting slower.
