# 🎬 TikTok Text Trend Generator

Automated with GitHub Actions

Generate viral TikTok-style content **automatically every day** - completely FREE, no APIs, no costs!

## ✨ Features
- ✅ **Daily Automation** - Runs every day at 7am UTC
- ✅ **Zero Cost** - GitHub Actions runs free on public repos
- ✅ **No API Keys** - Pure JavaScript generator
- ✅ **Auto-Saved** - All posts stored in `/data/history.json`
- ✅ **Easy Viewing** - Today's post in `/data/today.md`
- ✅ **Customizable** - Add your own hooks, questions, and stories

## 📁 What Gets Generated
Each post includes:
1. **Hook** - Attention-grabbing opening line
2. **Question** - Engagement-driving prompt
3. **Story** - Emotional narrative
4. **Hashtags** - Ready to copy-paste

## 🚀 How It Works
1. **GitHub Actions** triggers daily (7am UTC)
2. **JavaScript generator** picks random content
3. **Files update** automatically in your repo
4. **History saved** for reference

## 📊 View Your Content
- **All posts:** `/data/history.json`
- **Today's post:** `/data/today.md`
- **Workflow runs:** Go to "Actions" tab on GitHub

## ⚙️ Customize It
Edit `generate-content.js` to add your own:
- Hooks
- Questions
- Stories
- Hashtags
- Schedule time

## 🔄 Manual Trigger
Instead of waiting for the daily run:
1. Go to **Actions** tab
2. Select **"Generate TikTok Text Content Daily"**
3. Click **"Run workflow"**
4. Choose **main** branch
5. Click **"Run workflow"**
Content will generate immediately!

## 📅 Schedule
The workflow runs at **7am UTC daily**. To change:
1. Edit `.github/workflows/generate-tiktok-content.yml`
2. Change the `cron: '0 7 * * *'` line
3. Use [cron.guru](https://cron.guru) to find your time

## 🤖 Next Steps
- ✅ Workflow created
- ✅ Daily automation running
- Optional: Add social media auto-posting (Twitter, Discord, etc.)
- Optional: Expand content library

## 📝 License
MIT - Feel free to use and modify!

---
**Made with ❤️ by GitHub Copilot** - Zero cost, fully automated, always generating fresh content!