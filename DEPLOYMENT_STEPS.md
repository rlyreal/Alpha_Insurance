# Printable Step-by-Step Deployment Guide

Print this document and check off each step as you complete it!

---

## ✅ STEP 1: PREPARE YOUR LOCAL ENVIRONMENT

**Time: 5 minutes**

- [ ] Open PowerShell at: `C:\Users\USER\Desktop\Website`
- [ ] Create `.env` files from examples:
  ```powershell
  # Copy templates
  Copy-Item backend\.env.example backend\.env
  Copy-Item frontend\.env.example frontend\.env
  ```

- [ ] Edit `backend/.env`:
  - [ ] Set `SUPABASE_URL=https://YOUR-PROJECT-ID.supabase.co`
  - [ ] Set `SUPABASE_KEY=YOUR_ANON_KEY_HERE`
  - [ ] Leave others as default
  - [ ] Save file (Ctrl+S)

- [ ] Edit `frontend/.env`:
  - [ ] Set `REACT_APP_API_URL=http://localhost:5000`
  - [ ] Save file (Ctrl+S)

---

## ✅ STEP 2: TEST LOCALLY

**Time: 5 minutes**

Open 2 PowerShell windows in your workspace root:

**Window 1 - Backend:**
```powershell
cd backend
npm install
npm run dev
```
- Wait for: `"Motor Insurance API running on port 5000"`
- **Keep this running! Don't close it!**

**Window 2 - Frontend:**
```powershell
cd frontend
npm install
npm start
```
- Browser should automatically open `http://localhost:3000`
- You should see login page
- **Keep this running! Don't close it!**

**Test Login:**
- [ ] Enter admin username and password
- [ ] Should either login or show error
- [ ] Check frontend and backend console for issues
- [ ] Fix any errors before deploying

**When working:**
- [ ] Close both terminals (Ctrl+C)
- [ ] Proceed to Step 3

---

## ✅ STEP 3: PUSH CODE TO GITHUB

**Time: 2 minutes**

In PowerShell at workspace root:

```powershell
# Check what you're about to push
git status
# You should see .env files are NOT listed (good!)
# You should see modified files listed

# Add all changes
git add .

# Commit your changes
git commit -m "Initial deployment setup"

# Create GitHub remote
git remote add origin https://github.com/YOUR-USERNAME/Alpha-Insurance.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

**What to see:**
- [ ] PowerShell shows files being pushed
- [ ] When done, you see: `[new branch]   main -> main`

**Verify on GitHub:**
- [ ] Go to https://github.com/YOUR-USERNAME/Alpha-Insurance
- [ ] Should see your code (backend, frontend folders)

---

## ✅ STEP 4: DEPLOY BACKEND TO VERCEL

**Time: 5-10 minutes**

1. [ ] Go to https://vercel.com/dashboard
2. [ ] Click "Add New" → "Project"
3. [ ] Select repository: `Alpha-Insurance`
4. [ ] Click "Import"

**Configure:**
1. [ ] Project Name: `alpha-insurance-backend`
2. [ ] Framework Preset: `Other`
3. [ ] Root Directory: Click "Edit" → Select `backend`
4. [ ] Click "Environment Variables"

**Add Variables** (Get from Supabase → Settings → API):
| Name | Value |
|------|-------|
| SUPABASE_URL | https://YOUR-ID.supabase.co |
| SUPABASE_KEY | Your anon key here |
| NODE_ENV | production |

- [ ] All three variables entered
- [ ] Click "Deploy"

**Wait for Deployment:**
- [ ] Watch the blue progress bar
- [ ] When you see green checkmark ✅, it's done
- [ ] Copy the URL shown: `https://alpha-insurance-backend-XXXX.vercel.app`
- [ ] **Save this URL - you'll need it later!**

**Test Backend:**
- [ ] Visit: `https://your-backend-url.vercel.app/api/health`
- [ ] Should see: `{"status": "ok"}` or similar
- [ ] If error, check Vercel Logs (click deployment)

---

## ✅ STEP 5: DEPLOY FRONTEND TO VERCEL

**Time: 5-10 minutes**

1. [ ] Go to https://vercel.com/dashboard (if you left)
2. [ ] Click "Add New" → "Project"
3. [ ] Select repository: `Alpha-Insurance` (again)
4. [ ] Click "Import"

**Configure:**
1. [ ] Project Name: `alpha-insurance-frontend`
2. [ ] Framework Preset: `Create React App`
3. [ ] Root Directory: Click "Edit" → Select `frontend`
4. [ ] Click "Environment Variables"

**Add Variable:**
| Name | Value |
|------|-------|
| REACT_APP_API_URL | https://alpha-insurance-backend-XXXX.vercel.app |

(Use the backend URL from Step 4!)

- [ ] Variable entered
- [ ] Click "Deploy"

**Wait for Deployment:**
- [ ] Watch for blue progress bar
- [ ] When you see green checkmark ✅, it's done
- [ ] Copy the URL shown: `https://alpha-insurance-frontend-XXXX.vercel.app`
- [ ] **Save this URL!**

**Test Frontend:**
- [ ] Visit your frontend URL in browser
- [ ] Should see login page
- [ ] If blank page or error, check Vercel build logs

---

## ✅ STEP 6: CONFIGURE CORS IN BACKEND

**Time: 3 minutes**

Open file: `backend/index.js` in VS Code

Find the CORS section (around line 15-30). Make sure it looks like:

```javascript
app.use(cors({
  origin: function (origin, callback) {
    if (!origin) return callback(null, true);
    if (origin.includes('localhost') || origin.includes('127.0.0.1')) {
      return callback(null, true);
    }
    if (origin.includes('vercel.app')) {  // ← THIS IS NEEDED
      return callback(null, true);
    }
    callback(new Error('Not allowed by CORS'));
  },
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
  optionsSuccessStatus: 200
}));
```

**Check:**
- [ ] `origin.includes('vercel.app')` line is present
- [ ] File is saved (Ctrl+S)

**Push changes:**
```powershell
git add backend/index.js
git commit -m "Update CORS for production"
git push
```

**Watch Vercel:**
- [ ] Go to Vercel backend project → Deployments
- [ ] Should see new deployment starting
- [ ] Wait for green checkmark ✅

---

## ✅ STEP 7: CONFIGURE SUPABASE SETTINGS

**Time: 3 minutes**

1. [ ] Go to https://app.supabase.com
2. [ ] Select your project
3. [ ] Go to **Authentication** → **URL Configuration**
4. [ ] Under "Redirect URLs", add:
   - [ ] `https://alpha-insurance-frontend-XXXX.vercel.app/`
   - [ ] `https://alpha-insurance-frontend-XXXX.vercel.app/records`
5. [ ] Click "Save"

**Add FRONTEND_URL to Backend:**
1. [ ] Go to Vercel → Backend Project
2. [ ] Settings → Environment Variables
3. [ ] Find `FRONTEND_URL`
4. [ ] Change value to your frontend URL
5. [ ] Click "Save"
6. [ ] Go to Deployments → Latest → Click "Redeploy"
7. [ ] Wait for green checkmark ✅

---

## ✅ STEP 8: END-TO-END TEST

**Time: 5 minutes**

**Test 1: Frontend Loads**
- [ ] Visit: `https://your-frontend-url.vercel.app`
- [ ] Should see login page
- [ ] Page should be styled (not blank)

**Test 2: Open DevTools**
- [ ] Press F12
- [ ] Go to Console tab
- [ ] Should NOT see red errors

**Test 3: Try Login**
- [ ] Enter admin username
- [ ] Enter admin password
- [ ] Click Login
- [ ] Watch console for errors
- [ ] Should either login or show error message

**Test 4: Check for CORS Errors**
- [ ] If CORS error appears:
  - [ ] Go back to Step 6 (update CORS)
  - [ ] Push code again
  - [ ] Wait for Vercel redeploy
  - [ ] Hard refresh: Ctrl+Shift+R
  - [ ] Try login again

**If Everything Works:**
- [ ] 🎉 Congratulations! Your app is deployed!
- [ ] Go to Step 9 (Optional)

**If Something Breaks:**
- [ ] See TROUBLESHOOTING_GUIDE.md
- [ ] OR continue to Step 9 and debug

---

## ✅ STEP 9: MONITORING & NEXT STEPS

**Time: 5 minutes**

**Enable Vercel Analytics (Optional):**
1. [ ] Go to Vercel project → Settings
2. [ ] Look for Analytics section
3. [ ] Click "Enable Web Analytics"

**Set Up Basic Monitoring:**
1. [ ] Bookmark Vercel dashboard: https://vercel.com/dashboard
2. [ ] Bookmark Supabase dashboard: https://app.supabase.com
3. [ ] Check Vercel analytics weekly

**Create a Backup Plan:**
1. [ ] Your code is on GitHub (backed up!)
2. [ ] Your database is on Supabase (backed up!)
3. [ ] You can redeploy anytime by pushing to GitHub

**Document Your Deployment:**
- [ ] Save these URLs somewhere safe:
  - Backend: https://alpha-insurance-backend-XXXX.vercel.app
  - Frontend: https://alpha-insurance-frontend-XXXX.vercel.app
  - Supabase: https://app.supabase.com (your project)

---

## ✅ FINAL CHECKLIST

Verify everything is working:

- [ ] Frontend URL loads login page
- [ ] No console errors (F12 → Console)
- [ ] Can enter username/password
- [ ] Can click login
- [ ] Either logs in or shows error (no crash)
- [ ] Backend health endpoint works
- [ ] Supabase database is accessible
- [ ] All environment variables set on Vercel
- [ ] CORS configured for production
- [ ] Code is on GitHub
- [ ] Both Vercel projects are active

---

## 🎉 DEPLOYMENT COMPLETE!

Your application is now live on the web!

**What's Next?**
- ✅ Share your frontend URL with users: `https://your-frontend.vercel.app`
- ✅ Monitor performance in Vercel Analytics
- ✅ Add custom domain (optional)
- ✅ Plan feature updates
- ✅ Set up backup/disaster recovery

---

## 📞 QUICK HELP

**Frontend blank or won't load?**
→ Check Vercel frontend deploymentlogs for build errors

**Login doesn't work?**
→ Check backend is deployed and REACT_APP_API_URL is correct

**CORS error in console?**
→ Update backend/index.js, push to GitHub, wait for redeploy

**Can't access database?**
→ Check SUPABASE_URL and SUPABASE_KEY in Vercel backend settings

**Need more help?**
→ Read TROUBLESHOOTING_GUIDE.md (in your workspace)

---

---

**Completed on:** ____________________

**Time taken:** ____________________

**Notes:** ____________________________________________________________________________

____________________________________________________________________________

---

## 🎯 Success Criteria

You've successfully deployed when:
1. ✅ Frontend URL works in browser
2. ✅ No console errors (F12)
3. ✅ Login page appears
4. ✅ Can attempt to login
5. ✅ Backend health endpoint responds
6. ✅ No CORS errors

---

**Good luck! You've got this!** 🚀

For detailed information, see:
- VERCEL_DEPLOYMENT_GUIDE.md (complete guide)
- TROUBLED_GUIDE.md (if issues)
- ARCHITECTURE.md (how it works)
