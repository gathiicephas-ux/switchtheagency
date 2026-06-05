# 🚀 Push to GitHub - Quick Guide

Follow these simple steps to push your Switch Events website to GitHub:

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and log in (create account if needed)
2. Click the **"+"** icon in the top right
3. Select **"New repository"**
4. Name it: `switch-events` or `switch-experiential-events`
5. Add description: "Premium website for Switch Experiential Events"
6. Choose **Public** (so it's accessible to everyone)
7. Click **"Create repository"**

## Step 2: Initialize Git Locally

Open Command Prompt or PowerShell and navigate to your project folder:

```bash
cd C:\Users\LENOVO\switchevents
```

Initialize git:

```bash
git init
```

## Step 3: Add Your Repository Origin

Replace `YOUR_USERNAME` with your GitHub username:

```bash
git remote add origin https://github.com/YOUR_USERNAME/switch-events.git
```

## Step 4: Stage All Files

Add all files to git:

```bash
git add .
```

Verify files are staged:

```bash
git status
```

You should see:
- ✅ index.html
- ✅ README.md
- ✅ WEBSITE_UPDATES.md
- ✅ GITHUB_SETUP.md (this file)
- ✅ .gitignore
- ✅ images/ (all 34 images)

## Step 5: Create Your First Commit

```bash
git commit -m "Initial commit: Add Switch Events website with premium design and image gallery"
```

## Step 6: Push to GitHub

Rename main branch to 'main' (if needed):

```bash
git branch -M main
```

Push your code:

```bash
git push -u origin main
```

You'll be prompted to authenticate:
- Use your GitHub username
- Create a **Personal Access Token** instead of password:
  1. Go to GitHub Settings > Developer Settings > Personal Access Tokens
  2. Click "Generate new token"
  3. Give it access to "repo" (full control)
  4. Copy the token and paste it when prompted

## Step 7: Verify on GitHub

1. Go to https://github.com/YOUR_USERNAME/switch-events
2. You should see all your files and images!
3. Click on `index.html` to preview the code

## Step 8: Enable GitHub Pages (Optional but Recommended)

To make your website live at `yourusername.github.io/switch-events`:

1. Go to your repository on GitHub
2. Click **Settings** (gear icon)
3. Scroll to **Pages** section
4. Under "Source", select **Deploy from a branch**
5. Choose **main** branch and **/ (root)** folder
6. Click **Save**
7. Wait 1-2 minutes, then visit your live site!

**Your website will be at:**
```
https://YOUR_USERNAME.github.io/switch-events
```

## 🔄 Making Updates Later

Whenever you make changes to your website:

```bash
# 1. Check what changed
git status

# 2. Stage changes
git add .

# 3. Commit with a message
git commit -m "Update: Add new portfolio images"

# 4. Push to GitHub
git push origin main
```

## 📸 Adding New Images

1. Save new images to the `images/` folder
2. Update `index.html` to reference them
3. Commit and push:

```bash
git add images/ index.html
git commit -m "Add new event photos to gallery"
git push origin main
```

## ✅ Troubleshooting

### "fatal: 'origin' does not appear to be a 'git' repository"

Run this command in your project folder:
```bash
git remote add origin https://github.com/YOUR_USERNAME/switch-events.git
```

### "fatal: The current branch main has no upstream branch"

Run:
```bash
git push -u origin main
```

### "updates were rejected because the remote contains work that you do not have locally"

Run:
```bash
git pull origin main
git push origin main
```

### Images not showing on GitHub Pages

Make sure:
1. Image files are in `images/` folder
2. File paths in `index.html` are: `images/filename.jpg`
3. Filenames match exactly (case-sensitive on Linux)
4. All images are committed: `git add images/`

## 🌐 Custom Domain (Optional)

To use a custom domain like `switch-events.com`:

1. Buy domain from GoDaddy, Namecheap, etc.
2. In GitHub repo Settings > Pages
3. Under "Custom domain", enter your domain
4. Follow DNS setup instructions from your domain registrar

## 📞 Support

If you have issues:
1. Check GitHub documentation: https://docs.github.com
2. Contact GitHub Support: support@github.com
3. Ask in GitHub discussions: https://github.com/YOUR_USERNAME/switch-events/discussions

---

**That's it! Your website is now on GitHub! 🎉**

Share your repository link with the team:
```
https://github.com/YOUR_USERNAME/switch-events
```

Live website:
```
https://YOUR_USERNAME.github.io/switch-events
```
