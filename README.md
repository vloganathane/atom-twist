# Atom Twist - Website

This folder contains the landing page and privacy policy for Atom Twist.

## 📁 Files

- **index.html** - Main landing page with chemistry-themed design
- **privacy.html** - Comprehensive privacy policy (GDPR/COPPA compliant)

## 🎨 Features

### Landing Page (index.html)
- ⚛️ Chemistry-inspired animated background
- 📱 Fully responsive design
- ✨ Smooth animations and transitions
- 🎯 Clear call-to-action buttons
- 📊 Stats showcase (90+ levels, 50+ elements, etc.)
- 🖼️ Screenshot gallery
- 🌙 Modern dark theme header

### Privacy Policy (privacy.html)
- 📄 GDPR/COPPA/CCPA compliant
- 🔒 Clear data collection disclosure
- 👶 Children's privacy section
- 📱 AdMob integration details
- ⚖️ User rights explanation
- 📞 Contact information

## 🚀 Deployment Options

### Option 1: GitHub Pages (Free, Recommended)
```bash
# 1. Create a new repo or use existing
# 2. Push website folder contents
git add website/
git commit -m "Add website"
git push origin main

# 3. Enable GitHub Pages
# Go to repo Settings → Pages → Source: main branch → /website folder
# Your site will be at: https://yourusername.github.io/atom-twist-7/
```

### Option 2: Netlify (Free)
1. Sign up at https://netlify.com
2. Drag & drop the `website` folder
3. Get instant URL like: `atom-twist.netlify.app`
4. Optional: Add custom domain

### Option 3: Vercel (Free)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd website
vercel

# Follow prompts for instant deployment
```

### Option 4: Firebase Hosting (Free)
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login and init
firebase login
firebase init hosting

# Deploy
firebase deploy
```

## 🔗 Update URLs

After deployment, update these URLs in the files:

### In index.html:
- Line 112: Update Google Play URL (when published)
- Line 115: Update beta test URL
- Line 209: Update Google Play URL

### In STORE-LISTING.md:
- Add your deployed privacy policy URL

### In Play Console:
- Privacy Policy URL field → Your deployed privacy.html URL

## 📝 Customization

### Colors (Both Files)
Update CSS variables in `:root`:
```css
--primary-blue: #2196F3;
--primary-purple: #9C27B0;
--accent-green: #4CAF50;
/* etc. */
```

### Screenshots (index.html)
Replace placeholder paths with actual screenshot URLs:
```html
<img src="assets/screenshots/screenshot_01.png" ...>
```

### Contact Info
Update email address throughout both files (currently: vloganathane@gmail.com)

## 🎯 SEO Optimization

Both pages include:
- ✅ Meta descriptions
- ✅ Open Graph tags
- ✅ Semantic HTML
- ✅ Mobile-responsive
- ✅ Fast loading (no external dependencies)

## 📊 Analytics (Optional)

Add Google Analytics by inserting before `</head>`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR_GA_ID');
</script>
```

## 🔒 Security

- No external scripts (except optional analytics)
- No cookies required
- All styling inline (no CDN dependencies)
- Static files only

## 📱 Testing

Test on multiple devices:
```bash
# Local testing
cd website
python3 -m http.server 8000
# Visit: http://localhost:8000

# Or use any HTTP server
npx http-server
```

## ✅ Checklist Before Going Live

- [ ] Update all "YOUR_URL_HERE" placeholders
- [ ] Replace screenshot placeholder paths
- [ ] Add actual Google Play Store URL
- [ ] Test on mobile devices
- [ ] Verify privacy policy links work
- [ ] Check all navigation links
- [ ] Test contact email links
- [ ] Add Google Analytics (optional)
- [ ] Submit privacy policy URL to Play Console

## 🎨 Theme Customization

The chemistry theme uses:
- Gradient backgrounds (purple, blue, pink)
- Floating atom animations
- Element-inspired color palette
- Modern card-based layout

Feel free to adjust colors and animations to match your brand!

## 📞 Support

Questions? Email: vloganathane@gmail.com

---

**Status:** ✅ Ready for deployment!
