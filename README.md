# May Tracker - Android PWA App

A beautiful, real-time May tracker app that you can install directly to your Android home screen!

## Quick Setup (Easiest)

1. **Open in Chrome/Firefox**
   - Upload these files to a web hosting service (like Netlify, GitHub Pages, Vercel, or Firebase)
   - Or use a local server (see below)

2. **Install to Home Screen**
   - Open the app in Chrome on Android
   - Tap the ⋮ menu (three dots)
   - Select "Install app" or "Add to Home screen"
   - Accept the installation
   - ✨ The app will appear on your home screen!

## Files Included

- **index.html** - Main app file (everything in one file)
- **manifest.json** - PWA manifest (tells Android how to install it)
- **service-worker.js** - Offline functionality
- **README.md** - This file

## Quick Local Server (Testing)

### On Mac/Linux:
```bash
cd /path/to/files
python3 -m http.server 8000
```

### On Windows:
```bash
cd path\to\files
python -m http.server 8000
```

Then open: **http://localhost:8000** in Chrome on your Android phone

## Deploy to Web (Free Options)

### **Netlify (Easiest)**
1. Go to [netlify.com/drop](https://netlify.com/drop)
2. Drag & drop your 3 files
3. Get a shareable link instantly
4. Open link on Android → Install to home screen

### **GitHub Pages**
1. Create a GitHub account & repo
2. Upload the 3 files
3. Enable Pages in Settings → Pages
4. Visit your deployed site on Android → Install

### **Firebase Hosting**
1. Run: `firebase init hosting`
2. Deploy: `firebase deploy`
3. Open on Android → Install

### **Vercel**
1. Upload to GitHub
2. Connect to [vercel.com](https://vercel.com)
3. Auto-deploys & gives you a URL
4. Open on Android → Install

## Features

✅ Real-time countdown (updates every second)
✅ Shows time completed with percentage
✅ Shows time remaining with percentage
✅ Breaks down to days, hours, minutes, seconds
✅ Offline support (works without internet)
✅ Full-screen app experience
✅ Beautiful dark theme optimized for AMOLED screens
✅ Works on any Android device (Chrome, Firefox, Samsung browser)
✅ Respects safe area (notches & rounded corners)

## How It Works

1. The app calculates May 1 - May 31, 2026
2. Updates in real-time every second
3. Shows both completed and remaining time with exact percentages
4. Works offline thanks to Service Worker

## Tips

- **Best Experience**: Use Chrome or Samsung Internet browser
- **Save Data**: Once installed, the app works offline
- **Appearance**: Choose light or dark theme in browser settings
- **Accuracy**: Clock syncs with your device time

## Troubleshooting

**"Install app" option not showing?**
- Make sure you're in Chrome (not a different browser)
- The app needs to be hosted on HTTPS (except localhost)

**App crashes?**
- Clear Chrome cache: Settings → Storage → Clear Cache
- Uninstall and reinstall the app

**Offline doesn't work?**
- Service Worker takes 30 seconds to activate
- Try opening the app offline after 1 minute

## Questions?

The app is built with HTML5 + CSS3 + JavaScript - no frameworks needed! Feel free to customize the colors, add more features, or deploy it your own way.

Enjoy tracking May! 🚀
