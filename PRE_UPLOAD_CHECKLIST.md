# Pre-Upload Checklist for GitHub

Before uploading to GitHub, follow these steps to ensure a clean, professional repository.

## 🔒 Privacy & Security

### Remove Personal Test Data (Optional)
If you want to upload a clean template for others to use:

1. **Reset config.json to template values**:
   - Replace personal names with placeholders
   - Replace personal messages with examples
   - Keep file structure intact

**OR** keep your personal data if this is just for your Valentine (recommended).

## ✅ Files to Include

Make sure these files are present:

### Configuration Files
- ✅ `package.json` - Project dependencies
- ✅ `vercel.json` - Vercel deployment settings (NEW!)
- ✅ `netlify.toml` - Netlify alternative settings
- ✅ `vite.config.js` - Build configuration
- ✅ `eslint.config.js` - Code linting
- ✅ `.gitignore` - Excludes node_modules, dist, etc.

### Documentation
- ✅ `README.md` - Main documentation
- ✅ `DEPLOYMENT_GUIDE.md` - Detailed deployment instructions (NEW!)
- ✅ `DEPLOYMENT_CHECKLIST.md` - Step-by-step checklist (NEW!)
- ✅ `QUICK_START.md` - 5-minute quick start (NEW!)
- ✅ `CONFIGURATION_GUIDE.md` - Config help

### Project Files
- ✅ `index.html` - Entry point
- ✅ `config.json` - Your customizations
- ✅ `test-config.json` - Test configuration
- ✅ `src/` folder - All source code
- ✅ `public/` folder - Static assets
- ✅ `scripts/` folder - Build scripts

## ❌ Files to Exclude (Auto-ignored)

These are already in `.gitignore`:

- ❌ `node_modules/` - Dependencies (will be installed on Vercel)
- ❌ `dist/` - Build output (Vercel builds fresh)
- ❌ `package-lock.json` - Lock file (optionally excluded)
- ❌ `.vite/` - Vite cache
- ❌ `.vercel/` - Vercel local cache

## 📦 What Happens on Vercel

When you deploy to Vercel:

1. **Vercel reads** `vercel.json` for configuration
2. **Runs** `npm install` to download dependencies
3. **Runs** `npm run build` to create production files
4. **Deploys** the `dist/` folder to CDN
5. **Applies** caching and optimization automatically

You don't need to include `node_modules` or `dist` - Vercel creates them fresh!

## 🎯 Upload Methods

### Method 1: Web Upload (Easiest)
Simply drag all files to GitHub web interface.

### Method 2: GitHub Desktop
1. Install GitHub Desktop
2. Create repository
3. Add files
4. Commit & push

### Method 3: Git CLI
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

## 🚫 Common Mistakes to Avoid

1. ❌ **Don't** upload `node_modules/` folder manually
   - It's huge and unnecessary
   - `.gitignore` prevents this automatically

2. ❌ **Don't** include build artifacts
   - No `dist/` folder
   - Vercel builds fresh every time

3. ❌ **Don't** commit sensitive data
   - No API keys or passwords
   - No `.env` files with secrets

4. ✅ **Do** include all source files
   - All JavaScript/JSX files
   - All assets (images, audio)
   - All configuration files

## 📝 Repository Settings

### Recommended Settings:
- **Repository Name**: `valentine-website` or similar
- **Description**: "Valentine's Day Website" or "❤️ My Valentine 2026"
- **Visibility**: 
  - **Private**: If you want to keep it secret before sharing
  - **Public**: If you want to showcase it (works fine with Vercel)
- **Initialize**: Do NOT add README/License/gitignore (you already have them)

## 🔍 Verification Before Upload

Run this quick check:

```bash
# Check file structure
ls -la

# Should see:
# - package.json ✅
# - vercel.json ✅
# - .gitignore ✅
# - src/ folder ✅
# - public/ folder ✅
# - NO node_modules/ ✅

# Verify .gitignore works
git status

# Should NOT see node_modules or dist in untracked files
```

## ⚡ Quick Reference

| Action | What to Do |
|--------|-----------|
| Upload to GitHub | Drag all files EXCEPT node_modules/, dist/ |
| Deploy to Vercel | Connect GitHub repo, click Deploy |
| Update content | Edit config.json, push to GitHub |
| Add photos | Add to src/assets/, update config.json |
| Fix errors | Check Vercel logs, fix, push to GitHub |

## 🎉 Ready to Upload!

If you can check these boxes, you're ready:

- [ ] `.gitignore` is present
- [ ] `vercel.json` is present
- [ ] `config.json` is customized (or ready to customize)
- [ ] No `node_modules/` folder in your project
- [ ] No `dist/` folder in your project
- [ ] All your photos/songs are in place
- [ ] GitHub account ready
- [ ] Vercel account ready

## 📚 Next Steps

1. **Upload to GitHub** - See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) Step 3
2. **Deploy to Vercel** - See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) Step 4
3. **Share with your Valentine** - Copy the Vercel URL and send! 💕

---

**Need help?** Check [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for detailed instructions!
