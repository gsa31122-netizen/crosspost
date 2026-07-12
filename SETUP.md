# CrossPost — install & update guide

## One-time setup (about 5 minutes)

1. Go to **github.com** and sign up (free) if you don't have an account.
2. Click the **+** (top right) → **New repository**. Name it `crosspost`, keep it **Public**, click **Create repository**.
3. On the new repo page, click **uploading an existing file**, then drag in ALL files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`). Click **Commit changes**.
4. Go to the repo's **Settings** tab → **Pages** (left sidebar) → under *Branch* choose **main** and **/ (root)** → **Save**.
5. Wait ~1 minute, refresh the Pages screen — your app URL appears, like:
   `https://YOURNAME.github.io/crosspost/`

## Install it like an app

- **Computer (Chrome/Edge):** open your URL → click the **⬇ Install app** button in the header (or the install icon in the address bar). It gets its own window and icon.
- **iPhone:** open the URL in Safari → Share button → **Add to Home Screen**.
- **Android:** open the URL in Chrome → menu → **Add to Home screen** / **Install app**.

Enter your API keys in ⚙ Settings once — they're saved in the app.

## Updating (the whole point!)

When you get a new version of `index.html`:

1. Open your repo on github.com → click `index.html` → pencil icon (✏ Edit) → select all, paste the new version → **Commit changes**.
   (Or just drag-and-drop the new file over the old one via *Add file → Upload files*.)
2. That's it. The installed app checks for updates every time it opens — a "✨ New version ready" bar appears, tap **Update now**.

Your API keys, history, and settings survive updates (they live in the app's storage, not the file).
