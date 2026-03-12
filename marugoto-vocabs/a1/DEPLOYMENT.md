# Quick Deployment Guide

## Option 1: GitHub Pages (Recommended - Free & Easy)

1. **Create a GitHub account** (if you don't have one): https://github.com

2. **Create a new repository**:
   - Click "New repository"
   - Name it: `n5-vocabs` (or any name you like)
   - Make it **Public**
   - Don't initialize with README

3. **Upload files**:
   - Click "uploading an existing file"
   - Drag all files from the `n5-vocabs` folder
   - Click "Commit changes"

4. **Enable GitHub Pages**:
   - Go to repository Settings
   - Click "Pages" in left sidebar
   - Under "Source", select "main" branch
   - Click "Save"

5. **Access your app**:
   - Wait 2-3 minutes
   - Your app will be at: `https://your-username.github.io/n5-vocabs`

## Option 2: Netlify Drop (Super Easy - Free)

1. Go to: https://app.netlify.com/drop

2. Drag the entire `n5-vocabs` folder to the page

3. Done! You'll get a URL like: `https://random-name-12345.netlify.app`

## Option 3: Vercel (Free - Fastest)

1. Go to: https://vercel.com

2. Sign up with GitHub

3. Click "Add New" → "Project"

4. Import your GitHub repository

5. Deploy! URL will be: `https://n5-vocabs.vercel.app`

## Installing as an App

Once deployed, visit the URL on your phone:

### iOS (iPhone/iPad)
1. Open in Safari
2. Tap the Share button (box with arrow)
3. Scroll down and tap "Add to Home Screen"
4. Name it "N5 Vocabs"
5. Tap "Add"

### Android
1. Open in Chrome
2. Tap menu (⋮) in top right
3. Tap "Install app" or "Add to Home Screen"
4. Tap "Install"

### Desktop (Chrome/Edge)
1. Visit the site
2. Look for install icon (⊕) in address bar
3. Click "Install"

## Testing Locally

If you want to test before deploying:

1. Install Python (if not already installed)

2. Open terminal/command prompt in the `n5-vocabs` folder

3. Run:
   ```bash
   python -m http.server 8000
   ```

4. Visit: `http://localhost:8000`

## Note on Icons

The current icons are SVG placeholders. For better quality:

1. Create PNG versions of `icon-192.svg` and `icon-512.svg`
2. Name them `icon-192.png` and `icon-512.png`
3. Update `manifest.json` to use `.png` instead of `.svg`
4. Re-upload to your hosting

## Need Help?

- GitHub Pages not working? Check repository is Public
- Site not updating? Clear browser cache (Ctrl+Shift+Delete)
- PWA not installing? Must be served over HTTPS (all options above provide this)
