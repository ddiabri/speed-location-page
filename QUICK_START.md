# Quick Start - GitHub Pages Location Setup

## 🚀 5-Minute Setup

### 1. Create GitHub Repository
```bash
# Go to https://github.com/new
# Name: speed-location-page
# Public repository
# Click "Create repository"
```

### 2. Upload Files
```bash
cd C:\Users\ddiab\Speed\speed-location-page

git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/speed-location-page.git
git push -u origin main
```

### 3. Enable GitHub Pages
```
Repository Settings → Pages → Source: main branch → Save
```

### 4. Update Backend Config

Edit `backend/.env`:
```env
LOCATION_PAGE_URL=https://YOUR_USERNAME.github.io/speed-location-page
```

**Replace YOUR_USERNAME with your actual GitHub username!**

### 5. Restart Backend
```bash
cd C:\Users\ddiab\Speed\backend
# Press Ctrl+C to stop, then:
npm run dev
```

## ✅ Done!

Your location links will now use:
```
https://YOUR_USERNAME.github.io/speed-location-page?token=...
```

Instead of:
```
http://192.168.2.32:3000/loc?token=...
```

## 🧪 Test It

1. Generate a location token from your app
2. Check the `shareUrl` - it should be GitHub Pages URL
3. Open the URL in a browser
4. See the 🔒 HTTPS padlock (no warnings!)

## 📚 Full Documentation

See `GITHUB_PAGES_LOCATION_SETUP.md` for complete setup guide and troubleshooting.
