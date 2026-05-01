# 💪 GENZ FITNESS – Official Website

**Sivakasi's Premier Gym & Recreation Club**  
Open 2AM–11PM · Certified Trainer Raja · Chess, Volleyball, Hot Bath & More

---

## 🌐 Live Website
> Deployed at: `https://genz-fitness.vercel.app` *(update after deploy)*

---

## 📁 Project Files

```
genz-fitness/
├── index.html       ← Main website (fully self-contained)
├── vercel.json      ← Vercel deployment config
├── package.json     ← Project info
├── .gitignore       ← Git ignored files
└── README.md        ← This file
```

---

## 🚀 Step-by-Step: Deploy to GitHub + Vercel

### STEP 1 — Install Git (if not installed)
Download from: https://git-scm.com/downloads  
Run the installer → keep all defaults → click Finish.

---

### STEP 2 — Create a GitHub Repository

1. Go to **https://github.com** and sign in (or create a free account)
2. Click the **"+"** button (top right) → **"New repository"**
3. Fill in:
   - **Repository name:** `genz-fitness`
   - **Description:** `GENZ FITNESS Sivakasi – Official Website`
   - Set to **Public**
   - ❌ Do NOT check "Add README" (we already have one)
4. Click **"Create repository"**
5. Copy the repository URL shown — it looks like:  
   `https://github.com/YOUR_USERNAME/genz-fitness.git`

---

### STEP 3 — Upload Files to GitHub

Open **Command Prompt** (Windows) or **Terminal** (Mac/Linux) and run these commands one by one:

```bash
# Navigate to the folder where your files are
cd path/to/your/genz-fitness-folder

# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "Initial commit: GENZ FITNESS website"

# Connect to your GitHub repo (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/genz-fitness.git

# Push to GitHub
git branch -M main
git push -u origin main
```

✅ Your files are now on GitHub!

---

### STEP 4 — Deploy on Vercel

1. Go to **https://vercel.com** and click **"Sign Up"**
2. Choose **"Continue with GitHub"** → Authorize Vercel
3. On the dashboard click **"Add New Project"**
4. Find your **`genz-fitness`** repository → click **"Import"**
5. On the Configure Project page:
   - **Framework Preset:** select `Other`
   - Leave everything else as default
6. Click **"Deploy"** 🚀

⏳ Wait ~30 seconds…

✅ Your website is LIVE! Vercel gives you a URL like:  
`https://genz-fitness.vercel.app`

---

### STEP 5 — (Optional) Add a Custom Domain

1. In your Vercel project → click **"Settings"** → **"Domains"**
2. Type your domain (e.g. `genzfitness.com`) → click **"Add"**
3. Follow the DNS instructions to point your domain to Vercel
4. SSL certificate is added automatically — your site becomes `https://genzfitness.com`

---

## 🔄 How to Update the Website Later

After you make changes to `index.html`, just run:

```bash
git add .
git commit -m "Update: describe what you changed"
git push
```

Vercel will **automatically re-deploy** within seconds! ✅

---

## 📞 Contact

- **Phone / WhatsApp:** +91 81222 29652  
- **Email:** genzrecreations@gmail.com  
- **Address:** Opp. Mahindra Showroom, Thiruthangal Road, Sivakasi – 626 130

---

*Developed by BSBDevelopers*
