# 🚀 Push to GitHub - Complete Instructions

Your local repository is ready! Follow these steps to push to GitHub.

## ✅ What's Done:
- ✓ Git initialized locally
- ✓ All 60 files staged
- ✓ Initial commit created
- ✓ Ready to push!

## 📋 Step-by-Step Guide:

### Step 1: Create GitHub Repository (On GitHub.com)

1. Go to **https://github.com**
2. Log in to your account (create one if needed - it's free!)
3. Click the **"+"** icon in the top right corner
4. Select **"New repository"**
5. Fill in the details:
   - **Repository name**: `switchtheagency`
   - **Description**: "Professional website for Switch Experiential Events - Premium event production and experiential marketing solutions"
   - **Visibility**: Select **"Public"** (so anyone can see it)
   - **DO NOT** initialize with README, .gitignore, or license (we have our own)
6. Click **"Create repository"**

### Step 2: Copy Your Repository URL

After creating the repository, you'll see a page with:
```
https://github.com/YOUR_USERNAME/switchtheagency.git
```

**Copy this URL** - you'll need it in the next step.

### Step 3: Add Remote and Push (Run These Commands)

Open **Command Prompt** or **PowerShell** and run:

```bash
cd C:\Users\LENOVO\switchevents
```

Then run this command (replace YOUR_USERNAME with your actual GitHub username):

```bash
git remote add origin https://github.com/YOUR_USERNAME/switchtheagency.git
```

### Step 4: Rename Branch to Main (If Needed)

```bash
git branch -M main
```

### Step 5: Push Your Code

```bash
git push -u origin main
```

**This will prompt you to authenticate.** Choose one of these options:

**Option A: Personal Access Token (Recommended)**
1. Go to GitHub Settings > Developer settings > Personal access tokens
2. Click "Generate new token"
3. Give it a name: "Switch Events Website"
4. Select these permissions:
   - ✓ repo (full control of private repositories)
5. Click "Generate token"
6. Copy the token (it looks like: `ghp_xxxxxxxxxxxxx`)
7. When prompted in terminal, paste the token as your password
8. Press Enter

**Option B: GitHub CLI Authentication**
If prompted, you can select "Authorize with GitHub CLI" and follow the prompts.

**Option C: SSH (Advanced)**
If you have SSH keys set up, use:
```bash
git remote set-url origin git@github.com:YOUR_USERNAME/switchtheagency.git
git push -u origin main
```

## 🎉 Success!

After pushing successfully, you should see:
```
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

## ✅ Verify on GitHub

1. Go to https://github.com/YOUR_USERNAME/switchtheagency
2. You should see:
   - All your files listed
   - The images folder with all photos
   - Your README.md displayed
   - Commit history

## 🌐 Make It Live with GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (gear icon)
3. Click **Pages** in the left sidebar
4. Under "Source", select:
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes
7. Your site is LIVE at: **https://YOUR_USERNAME.github.io/switchtheagency**

## 📲 Share Your Website

After GitHub Pages is enabled, you can share:
- **Repository**: https://github.com/YOUR_USERNAME/switchtheagency
- **Live Website**: https://YOUR_USERNAME.github.io/switchtheagency

## 🔄 Future Updates

Whenever you make changes locally:

```bash
cd C:\Users\LENOVO\switchevents

# Make changes to files...

# Stage changes
git add .

# Commit with a message
git commit -m "Update: Add new portfolio images"

# Push to GitHub
git push origin main
```

## 🆘 Troubleshooting

### "fatal: could not read Username for 'https://github.com'"
- You need to authenticate. Use a Personal Access Token (see Step 5, Option A)

### "fatal: The current branch main has no upstream branch"
- Run: `git push -u origin main`

### "fatal: remote origin already exists"
- Run: `git remote remove origin`
- Then add it again with the correct URL

### "fatal: 'origin' does not appear to be a 'git' repository"
- Make sure you're in the correct directory: `cd C:\Users\LENOVO\switchevents`

### "ERROR: You are not authorized to access this resource"
- Check your GitHub token hasn't expired
- Create a new Personal Access Token

### Images not showing on GitHub Pages
- Make sure the `images/` folder is included in your push
- Check that filenames are correct (case-sensitive on Linux)
- Verify file permissions are correct

## 📚 Useful Resources

- GitHub Docs: https://docs.github.com
- Personal Access Tokens: https://github.com/settings/tokens
- GitHub Pages: https://pages.github.com
- Git Cheat Sheet: https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf

## ✨ That's It!

Your Switch Events website is now on GitHub and live for the world to see! 🎉

**Share the link:**
```
https://YOUR_USERNAME.github.io/switchtheagency
```

---

**Need Help?** Check the error messages above or visit GitHub Support: https://support.github.com
