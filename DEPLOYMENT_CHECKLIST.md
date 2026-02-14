# Quick Deployment Checklist

Use this checklist to ensure successful deployment to GitHub and Vercel.

## Before Uploading to GitHub

### Content Customization
- [ ] Updated `config.json` with your names
- [ ] Customized all text content (title, messages, letter)
- [ ] Set your preferred theme colors
- [ ] Added your photos to `src/assets/couple_photo/`
- [ ] Updated photo paths in `config.json`
- [ ] Added your songs to `src/assets/songs/` (if using custom)
- [ ] Updated song information in `config.json`
- [ ] Verified all file paths use forward slashes (`/`)

### Testing (Optional but Recommended)
- [ ] Ran `npm install` successfully
- [ ] Ran `npm run dev` and tested locally
- [ ] Checked all images display correctly
- [ ] Verified music player works
- [ ] Tested all interactive elements (buttons, gifts, envelope)
- [ ] Checked mobile responsiveness
- [ ] Verified spelling and grammar

### File Preparation
- [ ] Removed any personal/sensitive information
- [ ] Compressed large images (< 1MB recommended)
- [ ] Compressed audio files (< 5MB recommended)
- [ ] Verified `.gitignore` is present
- [ ] Confirmed `vercel.json` is present

## GitHub Upload

### Repository Creation
- [ ] Created GitHub account (or logged in)
- [ ] Created new repository
- [ ] Named repository (e.g., "valentine-website")
- [ ] Set repository to Public or Private
- [ ] Did NOT initialize with README

### File Upload
- [ ] Uploaded all project files to GitHub
- [ ] Included all folders (src/, public/, scripts/)
- [ ] Included all config files (package.json, vite.config.js, vercel.json)
- [ ] Verified files appear in GitHub repository
- [ ] Confirmed `node_modules/` was NOT uploaded (auto-ignored)

## Vercel Deployment

### Vercel Setup
- [ ] Created Vercel account (or logged in)
- [ ] Connected GitHub account to Vercel
- [ ] Clicked "Add New" → "Project"
- [ ] Imported GitHub repository

### Deployment Configuration
- [ ] Framework detected as "Vite"
- [ ] Build command: `npm run build`
- [ ] Output directory: `dist`
- [ ] Install command: `npm install`
- [ ] Left all other settings as default
- [ ] Clicked "Deploy"

### Post-Deployment
- [ ] Waited for build to complete (2-3 minutes)
- [ ] Deployment succeeded (no errors)
- [ ] Received deployment URL
- [ ] Visited site to verify it works

## Final Verification

### Functionality Check
- [ ] Site loads successfully
- [ ] All images display correctly
- [ ] Background images appear
- [ ] Gift images are visible
- [ ] Photo gallery works
- [ ] Music player controls work
- [ ] All songs play correctly
- [ ] Envelope animation works
- [ ] Letter displays properly
- [ ] All text is correct
- [ ] No console errors (F12 developer tools)

### Cross-Device Testing
- [ ] Tested on desktop browser
- [ ] Tested on mobile phone (or mobile view in browser)
- [ ] Tested on tablet (optional)
- [ ] Checked different browsers (Chrome, Safari, Firefox)

### Content Review
- [ ] All names are spelled correctly
- [ ] No typos in any text
- [ ] All dates/information is accurate
- [ ] Personal messages are as intended
- [ ] No test data or placeholder text visible

### Performance & Polish
- [ ] Site loads quickly (< 5 seconds)
- [ ] No broken images or links
- [ ] Animations work smoothly
- [ ] Audio quality is good
- [ ] No console warnings or errors

## Optional Enhancements

### Vercel Settings
- [ ] Customized Vercel subdomain (Settings → Domains)
- [ ] Added custom domain (optional)
- [ ] Enabled Vercel Analytics (optional)
- [ ] Set up preview deployments for testing

### SEO & Sharing
- [ ] Updated page title in `index.html` (optional)
- [ ] Added meta description (optional)
- [ ] Created shareable QR code (Vercel provides one)
- [ ] Saved deployment URL in safe place

## Sharing Your Site

### Before Sharing
- [ ] Did final walkthrough of entire site
- [ ] Checked site on your phone
- [ ] Confirmed everything works perfectly
- [ ] Prepared nice way to share the link

### Sharing Methods
- [ ] Direct link via text/email
- [ ] QR code (print or digital)
- [ ] Social media (if appropriate)
- [ ] Handwritten note with URL
- [ ] Custom redirect from your own domain

## Emergency Fixes

If something goes wrong after deployment:

### Quick Fixes
- [ ] Check Vercel dashboard for build errors
- [ ] Review build logs for specific issues
- [ ] Verify file paths in `config.json`
- [ ] Push fix to GitHub (auto-redeploys)
- [ ] Or redeploy manually in Vercel

### Common Issues Checklist
- [ ] All file paths use `/` not `\`
- [ ] Image files exist in correct folders
- [ ] Audio files are in MP3 format
- [ ] `config.json` has valid JSON syntax
- [ ] No missing commas or brackets

## Success! 🎉

- [ ] Site is live and working perfectly
- [ ] URL is saved and ready to share
- [ ] Tested multiple times
- [ ] Feeling confident and excited
- [ ] Ready to share with your Valentine! 💕

---

**Deployment URL**: ___________________________________

**Date Deployed**: ___________________________________

**Notes**: ___________________________________

---

**Tips for the Big Reveal**:
- Share the link at a special moment
- Consider timing (morning/evening/special occasion)
- Maybe pair it with flowers, a gift, or dinner
- Screenshot their reaction! 📸
- Keep the URL private until you're ready

**Congratulations on creating something special! ❤️**
