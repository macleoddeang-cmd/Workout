# Workout Log: offline web app with Google Drive backup

Files: index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png

## 1. Put it online (GitHub Pages, free)
1. Sign in at github.com and create a new repository (for example `workout`). Make it **Public** (free Pages needs that). The repository holds only the app, never your workout data.
2. On the new repository page choose **uploading an existing file**, drag in all 5 files from the zip (unzipped), and tap **Commit changes**.
3. Go to **Settings, then Pages**. Under Source choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. After about a minute your app is at `https://YOURNAME.github.io/workout/`.

## 2. Google Drive backup (about 10 minutes, once)
1. Go to console.cloud.google.com and create a project named `Workout Log`.
2. **APIs and Services, then Library**: search for **Google Drive API** and press Enable.
3. **OAuth consent screen** (also called Google Auth Platform): app name `Workout Log`, your email for support and contact, audience **External**.
   - Under **Data access**, add the scope `.../auth/drive.appdata` (private app folder only).
   - Under **Audience**, press **Publish app**. This stops Google from asking you to re-approve every week.
4. **Credentials, then Create credentials, then OAuth client ID**: type **Web application**. Under **Authorized JavaScript origins** add `https://YOURNAME.github.io` (no slash at the end, no `/workout`). Create it and copy the **Client ID**, which ends in `.apps.googleusercontent.com`.

## 3. On your phone
1. Open your app address in Chrome (Android) or Safari (iPhone) while online.
2. Add it to the home screen: Chrome menu, **Install app** or **Add to Home screen**; Safari Share button, **Add to Home Screen**.
3. **Open it from the home-screen icon** (on iPhone the icon keeps separate storage from Safari, so do the next steps there).
4. Go to **History**, paste the Client ID in the Google Drive box, tap **Save**, then approve access in Google's window. The chip at the top should read **Backed up**.

If Google shows "has not verified this app", tap **Advanced** and continue. The app can only see its own hidden folder, not your other Drive files.

## 4. Move your existing log
In the old online app: **History, then Copy as CSV**. In the new app: **History, then Restore from CSV**, paste, Import. (The old online backup lives in claude.ai and can't be read by the new app.)

## Good to know
- It works with no signal once you've opened it online one time. Changes back up the next time you are online.
- Your log is one hidden file in Drive and is merged with the phone on every open, newest entry wins. Two phones stay in step this way.
- If the chip says **Tap to reconnect**, tap it and approve again. That is Google's sign-in expiring, and it doesn't lose data.
- To update the app later, replace `index.html` (and `sw.js` if I send it) in the repository, then open the app twice online to pick up the change.
