# 🚀 Deploy to Netlify Guide

This guide will walk you through deploying the "From DNA to Protein" simulation to Netlify.

## 📋 Prerequisites

Before deploying, make sure you have:
- ✅ A [Netlify account](https://app.netlify.com/signup) (Free tier is sufficient)
- ✅ [Git installed](https://git-scm.com/downloads)
- ✅ A [GitHub](https://github.com/signup) account
- ✅ [Bun](https://bun.sh) installed locally (for testing the build)

## 📦 Project Status

Your project is **ready for deployment**:
- ✅ `netlify.toml` configuration created
- ✅ Build scripts configured
- ✅ All TypeScript errors fixed
- ✅ Production-optimized code
- ✅ Client-side only (no backend required)

## 🔧 Step-by-Step Deployment

### Option 1: Deploy via GitHub (Recommended)

#### Step 1: Initialize Git Repository

```bash
cd /home/z/my-project

# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: DNA to Protein 3D Simulation by Shaheem"
```

#### Step 2: Push to GitHub

1. Go to [GitHub](https://github.com/new)
2. Create a **new repository**
3. Name it: `dna-to-protein-simulation`
4. Make it **Public** (recommended)
5. Click **Create repository**

Then push your code:

```bash
# Add GitHub remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/dna-to-protein-simulation.git

# Push to GitHub
git branch -M main
git push -u origin main
```

#### Step 3: Connect to Netlify

1. Go to [Netlify](https://app.netlify.com/)
2. Click **"Add new site"** → **"Import an existing project"**
3. Select **GitHub** and authenticate
4. Find and select `dna-to-protein-simulation` repository
5. Click **"Import site"**

#### Step 4: Configure Build Settings

Netlify will auto-detect Next.js. Review these settings:

**Build Settings:**
- **Build command**: `bun run build`
- **Publish directory**: `.next/standalone`
- **Node version**: 18

If prompted, click **"Deploy site"**.

#### Step 5: Watch Deployment

Netlify will:
1. Clone your repository
2. Install dependencies
3. Build the application
4. Deploy to global CDN

This takes **2-5 minutes** for first deployment.

Your live site will be at:
```
https://your-site-name.netlify.app
```

### Option 2: Deploy via Netlify CLI

#### Step 1: Install Netlify CLI

```bash
bun install -g netlify-cli
```

#### Step 2: Login to Netlify

```bash
netlify login
```

This opens a browser to authenticate.

#### Step 3: Build the Project

```bash
cd /home/z/my-project

# Build for production
bun run build
```

#### Step 4: Deploy

```bash
netlify deploy --prod --dir=.next/standalone
```

Follow the prompts to:
- Choose/create a site
- Confirm deployment details

## 🎯 Option 3: Drag & Drop (Quickest)

#### Step 1: Build the Project

```bash
cd /home/z/my-project

# Build
bun run build
```

#### Step 2: Create Deploy Folder

```bash
# Create a clean deploy folder
mkdir -p deploy

# Copy built files
cp -r .next/standalone/* deploy/
cp -r public deploy/
```

#### Step 3: Deploy via Netlify

1. Go to [Netlify](https://app.netlify.com/)
2. Click **"Add new site"** → **"Deploy manually"**
3. Drag and drop the `deploy/` folder
4. Wait for upload and deployment (~2-3 minutes)

**⚠️ Note:** Drag & drop doesn't support auto-deploys on git push.

## 🔍 Verify Deployment

After deployment, check:

### 1. Test the Site
Visit your Netlify URL and verify:
- ✅ Loading screen appears
- ✅ 3D scene renders
- ✅ All 6 stages work
- ✅ Controls are functional
- ✅ "Created by Shaheem" is visible
- ✅ No console errors (F12)

### 2. Check Mobile Responsiveness
- Open site on mobile device
- Verify 3D scene works
- Check UI controls are usable

### 3. Test Performance
- Open browser DevTools (F12)
- Check Network tab for fast load times
- Verify smooth 60fps animation

## ⚙️ Netlify Configuration

### `netlify.toml` Settings

Your project includes a `netlify.toml` file with:

```toml
[build]
  command = "bun run build"
  publish = ".next/standalone"

[build.environment]
  NODE_VERSION = "18"
  BUN_VERSION = "1.0.0"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[plugins]]
  package = "@netlify/plugin-nextjs"
```

### Custom Domain (Optional)

To use a custom domain:

1. Go to **Site settings** → **Domain management**
2. Click **"Add custom domain"**
3. Enter your domain (e.g., `dna-simulation.com`)
4. Follow DNS instructions provided

## 🔄 Auto-Deploys

With GitHub connected, Netlify will **automatically redeploy** when you:

```bash
# Make changes
# Commit changes
git add .
git commit -m "Update: new feature"
# Push to GitHub
git push
```

Netlify detects the push and rebuilds automatically!

## 📊 Deployment URLs

### Default Netlify URL
```
https://random-name-12345.netlify.app
```

### Custom Site Name
Change site name in Netlify:
1. Go to **Site settings** → **Change site name**
2. Enter: `dna-to-protein-by-shaheem`
3. Result: `https://dna-to-protein-by-shaheem.netlify.app`

### Custom Domain
```
https://your-custom-domain.com
```

## 🐛 Troubleshooting

### Build Fails

**Issue:** Build errors during deployment

**Solution:**
```bash
# Test build locally first
bun run build

# Check for TypeScript errors
bun run lint
```

Fix any errors before pushing.

### 3D Scene Doesn't Load

**Issue:** Blank screen after loading

**Solution:**
1. Check browser console (F12) for errors
2. Ensure WebGL is enabled
3. Try different browser
4. Check Netlify deployment logs

### Slow Performance

**Issue:** Site loads slowly

**Solution:**
1. Check build size in Netlify
2. Enable CDN caching (automatic with Netlify)
3. Consider reducing particle count if needed

### Environment Variables

If you need environment variables:

1. Go to **Site settings** → **Environment variables**
2. Add key-value pairs
3. Redeploy to apply changes

## 📈 Optimizations Already Applied

Your project is optimized for Netlify:

### 1. Static Export
```javascript
// next.config.ts
output: "standalone"
```

### 2. Client-Side Only
- No server-side rendering
- No API routes
- No database dependencies
- Instant static delivery

### 3. Optimized Dependencies
- Tree-shaking enabled
- Minimal bundle size
- Fast load times

### 4. CDN Ready
- All assets served via Netlify CDN
- Global edge network
- Automatic HTTPS

## 📝 Post-Deployment Checklist

After deploying, verify:

- [ ] Site loads at Netlify URL
- [ ] Loading screen appears
- [ ] 3D scene renders correctly
- [ ] All 6 stages work
- [ ] Play/Pause controls function
- [ ] Progress slider works
- [ ] Stage buttons navigate correctly
- [ ] "Created by Shaheem" is visible
- [ ] Mobile version works
- [ ] No console errors
- [ ] Performance is smooth (60fps)
- [ ] Custom domain configured (optional)

## 🎉 Success!

Once deployed, your "DNA to Protein" simulation will be:

✅ Live on the web
✅ Accessible worldwide via Netlify CDN
✅ Auto-deployed on git push
✅ HTTPS secured
✅ High-performance
✅ Mobile responsive

### Share Your Site

After deployment, share:
```
https://your-site-name.netlify.app
```

With the description:
> "From DNA to Protein: A high-end 3D cellular simulation demonstrating genetic information flow. Created by Shaheem. Features six interactive stages with premium PBR rendering and cinematic quality."

## 📚 Additional Resources

- [Netlify Documentation](https://docs.netlify.com/)
- [Next.js on Netlify](https://docs.netlify.com/integrations/frameworks/next-js/)
- [Netlify Next.js Plugin](https://github.com/netlify/netlify-plugin-nextjs)
- [React Three Fiber Docs](https://docs.pmnd.rs/react-three-fiber)

## 🆘 Support

If you encounter issues:

1. Check Netlify deployment logs
2. Verify local build succeeds
3. Review browser console errors
4. Consult troubleshooting section above

---

**Ready to deploy? Start with Option 1 (GitHub) for the best experience!**

🚀 *Deploy your DNA to Protein simulation by Shaheem today!*
