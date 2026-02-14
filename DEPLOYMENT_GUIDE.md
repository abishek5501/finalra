# Deployment Guide: GitHub → Vercel

This guide walks you through uploading your Valentine's website to GitHub and deploying it on Vercel.

## 📦 Prerequisites

- GitHub account ([Create one here](https://github.com/signup))
- Vercel account ([Create one here](https://vercel.com/signup)) - can sign up with GitHub
- Your customized Valentine's website files

## 🚀 Step-by-Step Deployment

### Step 1: Prepare Your Files

Before uploading, ensure you've completed:
- [ ] Customized `config.json` with your personal information
- [ ] Added your photos to `src/assets/couple_photo/`
- [ ] Added your songs to `src/assets/songs/` (if using custom songs)
- [ ] Tested locally (optional but recommended)

### Step 2: Create GitHub Repository

1. **Go to GitHub** and login to your account

2. **Create a New Repository**:
   - Click the "+" icon (top right) → "New repository"
   - Repository name: `valentine-website` (or any name you prefer)
   - Description: "My Valentine's Day Website ❤️"
   - Choose **Public** or **Private** (both work with Vercel)
   - **DO NOT** initialize with README (your files already have one)
   - Click "Create repository"

### Step 3: Upload Files to GitHub

#### Option A: Web Upload (Easiest)

1. On your new repository page, click "uploading an existing file"
2. Drag ALL your project files into the upload area, OR click "choose your files"
3. **Important**: Upload the entire folder contents, including:
   - All files in root (package.json, vite.config.js, vercel.json, etc.)
   - All folders (src/, public/, scripts/, etc.)
4. GitHub will automatically ignore files listed in `.gitignore` (like `node_modules/`)
5. Add a commit message: "Initial commit - Valentine's website"
6. Click "Commit changes"

#### Option B: GitHub Desktop (Alternative)

1. Download [GitHub Desktop](https://desktop.github.com/)
2. Clone your new repository
3. Copy all your project files to the cloned folder
4. Commit and push changes

#### Option C: Git Command Line (For Advanced Users)

```bash
cd path/to/your/project
git init
git add .
git commit -m "Initial commit - Valentine's website"
git remote add origin https://github.com/YOUR_USERNAME/valentine-website.git
git branch -M main
git push -u origin main
```

### Step 4: Deploy to Vercel

#### Method 1: From GitHub (Recommended)

1. **Go to Vercel** ([vercel.com](https://vercel.com)) and sign in
   - Sign in with GitHub for seamless integration

2. **Import Project**:
   - Click "Add New" → "Project"
   - Click "Import Git Repository"
   - Authorize Vercel to access your GitHub account (if first time)
   - Find and select your `valentine-website` repository
   - Click "Import"

3. **Configure Project** (Auto-detected):
   - Framework Preset: **Vite** (should auto-detect)
   - Build Command: `npm run build` (should auto-fill)
   - Output Directory: `dist` (should auto-fill)
   - Install Command: `npm install` (should auto-fill)
   - **Leave all settings as default** - your `vercel.json` handles everything!

4. **Deploy**:
   - Click "Deploy"
   - Wait 2-3 minutes for deployment
   - 🎉 Your site is live!

5. **Get Your URL**:
   - Vercel provides a URL like: `valentine-website-abc123.vercel.app`
   - You can customize this in Project Settings

#### Method 2: Manual Upload (Alternative)

1. **Go to Vercel** ([vercel.com](https://vercel.com)) and sign in

2. **Upload Directly**:
   - Click "Add New" → "Project"
   - Click "Deploy without Git Provider"
   - Drag your project folder OR click browse
   - Click "Deploy"

**Note**: This method won't auto-deploy when you update GitHub. For continuous deployment, use Method 1.

### Step 5: Share Your Site! 💕

Your Valentine's website is now live! You'll get a URL like:
```
https://valentine-website-abc123.vercel.app
```

**Share it with your loved one using:**
- Direct link
- QR code (Vercel provides one)
- Custom domain (can be added in Vercel settings)

## 🔄 Making Updates

### If Deployed via GitHub (Method 1):

1. Make changes to your files locally
2. Upload/push changes to GitHub
3. Vercel **automatically** redeploys (takes ~2 minutes)
4. Your site updates with zero downtime!

### If Deployed Manually (Method 2):

1. Make changes to your files
2. Go to Vercel → Your Project → Settings
3. Click "Redeploy" and upload new files

## ⚙️ Vercel Settings

After deployment, you can customize:

### Custom Domain
Project Settings → Domains → Add Domain
- Free `.vercel.app` subdomain customization
- Or connect your own domain

### Environment Variables (if needed)
Project Settings → Environment Variables
- Add any API keys or secrets

### Preview Deployments
- Every GitHub push creates a preview URL
- Test changes before going live

## ❓ Troubleshooting

### Build Errors

**Issue**: "Build failed" on Vercel

**Solutions**:
1. Check your `config.json` for JSON syntax errors
2. Verify all file paths in `config.json` are correct
3. Ensure all referenced images/audio files exist
4. Check Vercel build logs for specific errors

### Images Not Showing

**Issue**: Images don't appear on deployed site

**Solutions**:
1. Verify file paths use `/` (forward slashes)
2. Check image files are in correct folders
3. Ensure images were uploaded to GitHub
4. Check file names match exactly (case-sensitive!)

### Audio Not Playing

**Issue**: Music doesn't play

**Solutions**:
1. Verify audio files are in MP3 format
2. Check file paths in `config.json`
3. Ensure audio files were uploaded to GitHub
4. Try smaller file sizes (< 5MB recommended)

### Site Not Updating

**Issue**: Changes don't appear on live site

**Solutions**:
1. Clear browser cache (Ctrl+Shift+R)
2. Check deployment succeeded on Vercel dashboard
3. Wait a few minutes for CDN to update
4. Verify you pushed changes to correct GitHub branch

## 📊 Project Structure

Make sure these files are in your GitHub repo:

```
valentine-website/
├── .gitignore           ✅ Excludes node_modules, build files
├── vercel.json          ✅ Vercel configuration
├── package.json         ✅ Dependencies
├── vite.config.js       ✅ Build settings
├── index.html           ✅ Entry point
├── config.json          ✅ Your customizations
├── README.md            ✅ Documentation
├── public/              ✅ Static assets
├── src/                 ✅ Source code
│   ├── App.jsx
│   ├── main.jsx
│   ├── assets/
│   │   ├── couple_photo/  ✅ Your photos
│   │   ├── songs/         ✅ Your music
│   │   └── gift/          ✅ Gift images
│   └── components/
└── scripts/

❌ node_modules/  (auto-excluded by .gitignore)
❌ dist/          (auto-excluded, built on Vercel)
```

## 🎯 Best Practices

1. **Test Locally First**: Run `npm run dev` before deploying
2. **Use Version Control**: Commit changes with meaningful messages
3. **Keep Assets Small**: Compress images and audio files
4. **Check JSON Syntax**: Use [JSONLint](https://jsonlint.com/) to validate
5. **Monitor Deployments**: Check Vercel dashboard for errors
6. **Backup Your Work**: Keep local copy of customizations

## 💡 Pro Tips

- **Private Surprise**: Deploy to Vercel first, then share when ready
- **Custom URL**: Customize your `.vercel.app` subdomain to something romantic
- **Analytics**: Enable Vercel Analytics to see when they visit
- **Preview Links**: Share preview URLs to friends for feedback first
- **Speed**: Vercel's global CDN makes your site load fast everywhere

## 🆘 Need Help?

1. **Vercel Documentation**: [vercel.com/docs](https://vercel.com/docs)
2. **GitHub Guides**: [guides.github.com](https://guides.github.com/)
3. **Check Build Logs**: Vercel dashboard shows detailed error messages
4. **Community**: Ask on [Vercel Discussions](https://github.com/vercel/vercel/discussions)

## 🎉 Success Checklist

Before sharing with your Valentine:

- [ ] Site deploys successfully
- [ ] All images load correctly
- [ ] Music plays properly
- [ ] All buttons work
- [ ] Mobile view looks good
- [ ] Spelling/grammar checked
- [ ] Names are correct
- [ ] Test on different devices
- [ ] Share the URL at the perfect moment! 💕

---

**Made with ❤️ for Valentine's Day**

Your love story deserves the perfect digital showcase. Enjoy sharing your creation!
