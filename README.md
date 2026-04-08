# StreamDesk — Twitch Dashboard

A mobile-friendly Twitch streamer dashboard you can host on GitHub Pages. Manage your stream from your phone while gaming on PS5.

## Features
- 📊 Live viewer count, uptime, follower count
- 🎮 Update stream title & game from your phone
- 📺 Run ads (Affiliate/Partner required)
- ✂️ Create clips
- 🎵 Music request system with a public link for viewers
- ✅ Approve / reject song requests
- 🚫 Block certain words from requests

## How to Host on GitHub Pages

### Step 1 — Upload to GitHub
1. Go to [github.com](https://github.com) and create a new repository
2. Name it anything (e.g. `stream-dashboard`)
3. Upload `index.html` to the repo

### Step 2 — Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select `main` branch and `/ (root)` folder
3. Click **Save**
4. Your site will be at: `https://yourusername.github.io/stream-dashboard/`

### Step 3 — Set up Twitch App
1. Go to [dev.twitch.tv/console](https://dev.twitch.tv/console)
2. Click **Register Your Application**
3. Fill in:
   - Name: anything (e.g. "StreamDesk")
   - **OAuth Redirect URL**: your GitHub Pages URL (e.g. `https://yourusername.github.io/stream-dashboard/`)
   - Category: Application Integration
4. Click **Create** and copy your **Client ID**

### Step 4 — Login
1. Open your GitHub Pages site
2. Paste your **Client ID**
3. Click **Connect with Twitch** — it will redirect you to Twitch to authorize
4. After authorizing, you'll be redirected back and logged in automatically!

## Music Requests
1. Go to **Music Requests** tab
2. Copy your request link
3. Post it in your Twitch chat: `!songrequest https://your-site-url`
4. Viewers open the link and submit songs
5. You approve/reject from the queue on your phone

## Notes
- Your access token is stored locally in your browser — it's never sent anywhere except Twitch's API
- Music requests are stored in your browser's localStorage, shared between the streamer view and the public request page on the same device/browser
- For production use across devices, you'd need a backend (Firebase, Supabase, etc.)
