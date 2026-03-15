# TrackDNA — Landing Page

> Identify Every Track. Know Every Key. Plan Every Set.

## 🚀 Deploy to Vercel (Get Your URL in 5 Minutes)

### Option A: Deploy via GitHub (Recommended)

1. **Create a GitHub account** (if you don't have one):
   - Go to https://github.com
   - Click "Sign Up" and create your account

2. **Create a new repository**:
   - Click the **+** icon → **New repository**
   - Name it: `trackdna-landing`
   - Set to **Public**
   - Click **Create repository**

3. **Upload the files**:
   - On the repo page, click **"uploading an existing file"**
   - Drag and drop BOTH files: `index.html` and `vercel.json`
   - Click **"Commit changes"**

4. **Deploy to Vercel**:
   - Go to https://vercel.com
   - Click **"Sign Up"** → Sign up with **GitHub**
   - Click **"Add New Project"**
   - Select your `trackdna-landing` repository
   - Click **"Deploy"**
   - Wait ~30 seconds

5. **Your URL is ready!** 🎉
   - Vercel gives you: `https://trackdna-landing.vercel.app` (or similar)
   - Use THIS URL for all your API registrations

### Option B: Deploy via Vercel CLI (Terminal)

```bash
# Install Vercel CLI
npm install -g vercel

# Navigate to the landing page folder
cd trackdna-landing

# Deploy
vercel

# Follow the prompts:
# - Log in with GitHub
# - Set project name: trackdna
# - Deploy
```

### Option C: Drag & Drop Deploy

1. Go to https://vercel.com/new
2. Scroll down to **"Import Third-Party Git Repository"** or use the CLI
3. Or simply zip these files and use Vercel's deploy feature

---

## 🌐 Custom Domain (Optional, Later)

Once deployed, you can add a custom domain:

1. Buy a domain:
   - **trackdna.co.za** (~R80-R120/year from domains.co.za or afrihost.com)
   - **trackdna.app** (~$12-15/year from Namecheap or Google Domains)

2. In Vercel Dashboard:
   - Go to your project → **Settings** → **Domains**
   - Add your custom domain
   - Update DNS records as instructed

---

## 📋 Use This URL For API Registrations

Once deployed, your URL (e.g., `https://trackdna-landing.vercel.app`) can be used for:

| API Service    | Where to enter the URL                    |
|---------------|-------------------------------------------|
| GetSongBPM    | Registration form → Website field         |
| Spotify       | Developer Dashboard → App Settings        |
| AudD          | Dashboard (optional, for branding)        |
| Supabase Auth | Redirect URLs in Auth settings            |

---

## 📁 Files

- `index.html` — The complete landing page (single file, no dependencies)
- `vercel.json` — Vercel deployment configuration
- `README.md` — This file
