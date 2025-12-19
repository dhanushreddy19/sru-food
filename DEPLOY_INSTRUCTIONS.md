# How to Deploy Your Website to GitHub Pages

## Step 1: Initialize Git Repository
```bash
git init
```

## Step 2: Add All Files
```bash
git add .
```

## Step 3: Create Initial Commit
```bash
git commit -m "Initial commit: SRU Food website"
```

## Step 4: Create GitHub Repository
1. Go to https://github.com and sign in
2. Click the "+" icon in the top right → "New repository"
3. Name it: `sru-food` (or any name you prefer)
4. Make it **Public** (required for free GitHub Pages)
5. **DO NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

## Step 5: Connect Local Repository to GitHub
After creating the repository, GitHub will show you commands. Use these:
```bash
git remote add origin https://github.com/YOUR_USERNAME/sru-food.git
git branch -M main
git push -u origin main
```
(Replace YOUR_USERNAME with your actual GitHub username)

## Step 6: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select branch: **main**
6. Select folder: **/ (root)**
7. Click "Save"

## Step 7: Access Your Live Website
Your website will be available at:
```
https://YOUR_USERNAME.github.io/sru-food/
```

**Note:** It may take a few minutes (up to 10 minutes) for the site to go live after enabling Pages.

## Important Notes:
- The repository must be **Public** for free GitHub Pages
- Your main HTML file should be named `index.html` for it to be the homepage
- Currently your main file is `food.html` - you may want to rename it to `index.html`

