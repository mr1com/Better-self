# Better self 🧠⚡

**A free app that replaces doomscrolling with learning.**
Swipe through short cards on cybersecurity, fitness, math, science and general knowledge, like Reels, but you leave smarter.

### 👉 [Open the app](https://mr1com.github.io/Better-self/)

<img src="screenshot.png" width="260" alt="Better self feed with an animated diagram card and the bottom navigation bar">

## What you get

- **Swipe feed** of fact cards and animated diagrams (attack flows, packets, how things work)
- **Quizzes** every few cards, harder as you improve, with missed cards coming back later
- **Mental math drills** and shortcut tricks
- **Streaks, XP and levels**, plus a progress screen with your correct and wrong answers
- **File analyzer:** upload a PDF, image, or text file and get a summary, key terms, and a ranking of what is useful for daily life, for papers or exams, or can be skipped
- **Your own cards** on any topic
- **Live news** from free feeds (cyber, tech and AI, world, health)
- **Daily limit** of 45 minutes, so it never turns into a new doomscroll
- Works **offline** with saved cards. 100% free, no account, no ads

## Install on your phone (Android, Chrome)

1. Open **https://mr1com.github.io/Better-self/** in Chrome.
2. Tap **⋮**, then **Add to Home screen** (or **Install app**).
3. Open it from your home screen.

That's it. It works right away with built-in cards, quizzes and math drills.

## Turn on AI features (free)

Fresh cards and the file analyzer need a free Google Gemini key.

1. Go to **https://aistudio.google.com**, sign in, tap **Get API key**, then **Create API key**, and copy it.
2. In the app, tap **Settings**, paste the key, and tap **Save**.
3. Optional: add more keys from other Google accounts, **one per line**. If one runs out of free quota, the app switches to the next automatically.
4. Tap **Refresh** to load new cards.

If the status shows "AI error", Google may have renamed its models. Open **Settings** and update the **Models** box with the current free Gemini model names.

## Privacy

- Your keys, progress, cards and uploaded files stay **in your own browser**. There is no server and no account.
- Uploaded files are sent only to Google's Gemini API using **your** key.
- **Never share your key or put it on GitHub.**

## Want your own copy with daily notifications?

Everyone can use the link above. If you also want playful reminder notifications from the app:

1. Click **Fork** at the top of this repo.
2. In your fork, go to **Settings**, then **Pages**. Set the source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
3. Open your new link `https://YOURNAME.github.io/Better-self/` on your phone and install it.
4. In the app, tap **Settings**, then **Set up notifications**, allow notifications, and tap **Copy**.
5. In your fork, go to **Settings**, **Secrets and variables**, **Actions**, **New repository secret**. Name it `PUSH_CONFIG` and paste the copied text.
6. Open the **Actions** tab and enable workflows. Run **Better self nudge** once to test.

Notifications arrive three times a day. To change the times, edit the `cron` line in `.github/workflows/nudge.yml` (times are in UTC).

## Good to know

- Free Gemini keys have daily limits, and Google changes model names from time to time.
- Cards written by AI can contain mistakes. Check facts before using them in a paper.
- Nutrition and fitness cards are general information, not personal medical advice.
- News comes from free public feeds and may occasionally fail to load.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Offline support and notifications |
| `manifest.webmanifest` | Lets you install it like an app |
| `icon.svg` | App icon |
| `.github/workflows/nudge.yml` | Scheduled notification sender |
