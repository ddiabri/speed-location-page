# Speed Delivery - Location Request Page

A standalone HTML page for collecting customer delivery locations via browser geolocation or manual input.

## 🎯 Purpose

This page is designed to be hosted on **GitHub Pages** (or any static hosting) to provide a secure HTTPS URL for location requests, while your backend API can remain on your local server or anywhere else.

## 🌐 How It Works

```
Customer clicks link
    ↓
https://yourusername.github.io/speed-location-page?token=abc123 (HTTPS ✅)
    ↓
Page loads and displays delivery info
    ↓
Customer shares location (automatically or manually)
    ↓
Location sent to your backend API (https://192.168.2.32:3000/api)
```

## 📋 Setup Instructions

### Step 1: Create GitHub Repository

1. **Create a new GitHub repository:**
   - Go to https://github.com/new
   - Repository name: `speed-location-page`
   - Description: "Location request page for Speed Delivery"
   - Public (required for GitHub Pages)
   - Click "Create repository"

### Step 2: Upload Files

**Option A: Using Git (Recommended)**

```bash
cd C:\Users\ddiab\Speed\speed-location-page

# Initialize git
git init

# Add files
git add .

# Commit
git commit -m "Initial commit: Speed Delivery location page"

# Add remote (replace 'yourusername' with your GitHub username)
git remote add origin https://github.com/yourusername/speed-location-page.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Option B: Using GitHub Web Interface**

1. Go to your repository: `https://github.com/yourusername/speed-location-page`
2. Click "Add file" → "Upload files"
3. Drag and drop `index.html`
4. Click "Commit changes"

### Step 3: Enable GitHub Pages

1. Go to repository Settings
2. Scroll to "Pages" in the left sidebar
3. Under "Source", select "main" branch
4. Click "Save"
5. Wait 1-2 minutes for deployment

Your page will be available at:
```
https://yourusername.github.io/speed-location-page
```

### Step 4: Update Backend Configuration

Add a new environment variable to your backend `.env` file:

```env
# Add this line to backend/.env
LOCATION_PAGE_URL=https://yourusername.github.io/speed-location-page
```

**Important:** Replace `yourusername` with your actual GitHub username!

### Step 5: Update API URL in index.html

Before uploading to GitHub, update the API_URL in `index.html` (line 252):

```javascript
// Change this line:
const API_URL = 'https://192.168.2.32:3000/api';

// To your backend URL:
// For local development:
const API_URL = 'https://192.168.2.32:3000/api';

// For production (when you deploy backend to cloud):
const API_URL = 'https://your-backend-api.com/api';
```

### Step 6: Update Backend to Generate GitHub Pages URLs

The backend needs to be updated to generate URLs pointing to your GitHub Pages instead of the local `/loc` endpoint.

## 🔧 Configuration

### Backend API URL

In `index.html`, line 252:
```javascript
const API_URL = 'https://192.168.2.32:3000/api';
```

Update this to match your backend server's URL.

### CORS Configuration

Your backend must allow requests from GitHub Pages. Add this to your backend CORS settings:

```javascript
// In backend/src/server.js
app.use(cors({
  origin: [
    'https://yourusername.github.io',
    // ... other origins
  ],
  credentials: true
}));
```

## 📱 Usage

### URL Format

```
https://yourusername.github.io/speed-location-page?token=TOKEN_HERE
```

### Example

```
https://yourusername.github.io/speed-location-page?token=a1b2c3d4e5f6
```

## ✨ Features

- ✅ **HTTPS by default** (via GitHub Pages)
- ✅ **Browser Geolocation API** (automatic location)
- ✅ **Manual coordinate entry** (fallback option)
- ✅ **Mobile responsive** design
- ✅ **One-time use** tokens
- ✅ **24-hour expiration**
- ✅ **No server required** (static hosting)

## 🔒 Security & Privacy

- Location data is sent directly to your backend API
- GitHub Pages only serves the HTML page (no data storage)
- HTTPS ensures encrypted communication
- Tokens expire after 24 hours
- Each token can only be used once

## 🌍 Browser Geolocation Requirements

For automatic geolocation to work:
- ✅ Page must be served over HTTPS (GitHub Pages provides this)
- ✅ User must grant location permission
- ✅ Device must have location services enabled

If geolocation fails, users can manually enter coordinates using Google Maps.

## 🧪 Testing

### Test Locally

1. Open `index.html` in a browser
2. Add `?token=test123` to the URL
3. Test the page functionality

Note: Local testing won't work with the API unless your backend CORS allows `file://` or `localhost`.

### Test on GitHub Pages

1. Deploy to GitHub Pages
2. Generate a real token from your mobile app
3. Open the GitHub Pages URL with the token parameter
4. Test location sharing

## 🚀 Production Deployment

### When Ready for Production:

1. **Deploy backend to cloud platform** (Railway, Render, Heroku, etc.)
   - Get permanent HTTPS URL (e.g., `https://speed-delivery-api.onrender.com`)

2. **Update API_URL in index.html:**
   ```javascript
   const API_URL = 'https://speed-delivery-api.onrender.com/api';
   ```

3. **Update backend environment variables:**
   ```env
   BASE_URL=https://speed-delivery-api.onrender.com
   LOCATION_PAGE_URL=https://yourusername.github.io/speed-location-page
   ```

4. **Update CORS settings** to allow GitHub Pages domain

5. **Push changes to GitHub** (page will auto-deploy)

## 📂 File Structure

```
speed-location-page/
├── index.html          # Main location request page
└── README.md          # This file
```

## 🐛 Troubleshooting

### Location request fails

**Check:**
- Backend API is running and accessible
- API_URL in index.html points to correct backend
- CORS is configured to allow GitHub Pages domain
- Token is valid and not expired

### Geolocation not working

**Reasons:**
- User denied location permission
- Page not served over HTTPS (GitHub Pages provides HTTPS)
- Browser doesn't support Geolocation API
- Device location services disabled

**Solution:** Use manual coordinate entry

### Token not found error

**Check:**
- Token exists in database
- Token hasn't expired (24 hours)
- Token hasn't been used already
- Backend is reachable

## 📝 Customization

### Styling

All CSS is inline in `index.html`. To customize:
- Colors: Search for `#667eea` and `#764ba2` (gradient colors)
- Logo: Change the emoji in line 241
- Fonts: Modify `font-family` in line 12

### Text Content

- Title: Line 242
- Subtitle: Line 243
- Privacy notice: Line 270-272

## 🔄 Updates

To update the page after deployment:

1. Edit `index.html` locally
2. Commit and push to GitHub:
   ```bash
   git add index.html
   git commit -m "Update location page"
   git push
   ```
3. Changes will be live in 1-2 minutes

## 💡 Alternative Hosting Options

Instead of GitHub Pages, you can also host on:

- **Netlify** (free, HTTPS, custom domains)
- **Vercel** (free, HTTPS, instant deployments)
- **Cloudflare Pages** (free, HTTPS, fast CDN)
- **Firebase Hosting** (free tier available)

All provide free HTTPS hosting for static HTML pages.

## 📧 Support

For issues or questions, check the main Speed Delivery documentation.

## 📜 License

Part of the Speed Delivery platform.
