# A/L Exam Master Plan – Study Tracker

A personal study tracker for A/L exam preparation, built as a single-page HTML app.

## Features
- Week-by-week study session tracking (Jul 1–27)
- Mark sessions as complete with progress bars
- Error log / notes section
- Countdown to exam day
- Data persisted in browser `localStorage`

## Deploy to Vercel via GitHub

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/al-exam-tracker.git
git push -u origin main
```

### 2. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **Add New → Project**
3. Import your `al-exam-tracker` repository
4. Leave all settings as default (Vercel auto-detects static HTML)
5. Click **Deploy**

Your tracker will be live at `https://al-exam-tracker.vercel.app` (or similar).

## Local Development

Just open `index.html` in any browser — no build step needed.
