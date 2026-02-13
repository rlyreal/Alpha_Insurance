# Deployment Checklist - Motor Insurance Application

Use this checklist to track your deployment progress step by step.

## PHASE 1: GitHub Setup ✅

- [ ] **1.1** Create new GitHub repository named `Alpha-Insurance`
- [ ] **1.2** Push code with these commands:
  ```powershell
  git remote add origin https://github.com/YOUR-USERNAME/Alpha-Insurance.git
  git branch -M main
  git push -u origin main
  ```
- [ ] **1.3** Verify code appears on GitHub
  - Visit: `https://github.com/YOUR-USERNAME/Alpha-Insurance`
  - Should see all folders (backend, frontend, etc.)

## PHASE 2: Prepare Project 📋

### Backend Preparation
- [ ] **2.1** Create `backend/.env` file with Supabase credentials:
  ```env
  SUPABASE_URL=https://YOUR-PROJECT-ID.supabase.co
  SUPABASE_KEY=YOUR_ANON_PUBLIC_KEY_HERE
  PORT=5000
  NODE_ENV=development
  FRONTEND_URL=http://localhost:3000
  ```
- [ ] **2.2** Verify `backend/vercel.json` exists (already configured)
- [ ] **2.3** Verify `backend/index.js` CORS is flexible

### Frontend Preparation
- [ ] **2.4** Create `frontend/.env` file:
  ```env
  REACT_APP_API_URL=http://localhost:5000
  ```
- [ ] **2.5** Verify `frontend/vercel.json` exists (already configured)

### Local Testing
- [ ] **2.6** Test backend locally:
  ```powershell
  cd backend
  npm install
  npm run dev
  ```
  ✅ Should see: "Motor Insurance API running on port 5000"

- [ ] **2.7** Test frontend locally (in another terminal):
  ```powershell
  cd frontend
  npm install
  npm start
  ```
  ✅ Should open browser at http://localhost:3000

- [ ] **2.8** Test login at `http://localhost:3000`
  ✅ Should accept admin credentials from Supabase

## PHASE 3: Deploy Backend 🚀

### Vercel Setup
- [ ] **3.1** Go to https://vercel.com/dashboard
- [ ] **3.2** Click "Add New" → "Project"
- [ ] **3.3** Select `Alpha-Insurance` repository
- [ ] **3.4** Click "Import"

### Configuration
- [ ] **3.5** Project Name: `alpha-insurance-backend` (or your choice)
- [ ] **3.6** Framework: Select "Other"
- [ ] **3.7** Root Directory: Select `backend` from dropdown

### Environment Variables
- [ ] **3.8** Add Environment Variables:
  | Variable | Value |
  |----------|-------|
  | SUPABASE_URL | https://YOUR-PROJECT.supabase.co |
  | SUPABASE_KEY | YOUR_ANON_KEY |
  | NODE_ENV | production |
  | FRONTEND_URL | (will update after frontend deploys) |

- [ ] **3.9** Click "Deploy"
- [ ] **3.10** Wait for deployment (1-2 minutes)
- [ ] **3.11** Note your backend URL:
  `https://alpha-insurance-backend-XXXX.vercel.app`

### Testing
- [ ] **3.12** Test backend is running:
  - Visit: `https://your-backend-url.vercel.app/api/health`
  - ✅ Should see response (e.g., `{"status": "ok"}`)

- [ ] **3.13** If test fails:
  - [ ] Check Vercel logs: Click "Deployments" → latest deployment
  - [ ] Verify SUPABASE_URL and SUPABASE_KEY are correct
  - [ ] Verify Supabase project is accessible
  - [ ] Check backend port env var is set correctly

## PHASE 4: Deploy Frontend 🎨

### Vercel Setup
- [ ] **4.1** Go to https://vercel.com/dashboard
- [ ] **4.2** Click "Add New" → "Project"
- [ ] **4.3** Select `Alpha-Insurance` repository again
- [ ] **4.4** Click "Import"

### Configuration
- [ ] **4.5** Project Name: `alpha-insurance-frontend` (or your choice)
- [ ] **4.6** Framework Preset: Select "Create React App"
- [ ] **4.7** Root Directory: Select `frontend` from dropdown

### Environment Variables
- [ ] **4.8** Add Environment Variable:
  | Variable | Value |
  |----------|-------|
  | REACT_APP_API_URL | https://your-backend.vercel.app |

  (Use the full URL from Phase 3.11)

- [ ] **4.9** Click "Deploy"
- [ ] **4.10** Wait for build (2-3 minutes)
- [ ] **4.11** Note your frontend URL:
  `https://alpha-insurance-frontend-XXXX.vercel.app`

### Testing
- [ ] **4.12** Visit your frontend URL in browser
  - ✅ Should see login page
  - No errors or blank page

- [ ] **4.13** Try logging in
  - ✅ Should either login successfully or show error
  - Don't expect logout button to appear yet

- [ ] **4.14** If page is blank or shows errors:
  - [ ] Open DevTools (F12)
  - [ ] Check Console tab for errors
  - [ ] Go to Vercel Deployments and check build logs
  - [ ] Verify REACT_APP_API_URL is correct in env vars

## PHASE 5: Configure Supabase 🔐

### CORS Configuration
- [ ] **5.1** Update `backend/index.js` CORS for production:
  ```javascript
  origin: function (origin, callback) {
    if (!origin) return callback(null, true);
    if (origin.includes('localhost')) return callback(null, true);
    if (origin.includes('vercel.app')) return callback(null, true);
    callback(new Error('Not allowed by CORS'));
  }
  ```

- [ ] **5.2** Push changes to GitHub:
  ```powershell
  git add backend/index.js
  git commit -m "Update CORS for production"
  git push
  ```
  ✅ Vercel will auto-redeploy

### Supabase Settings
- [ ] **5.3** Go to https://app.supabase.com
- [ ] **5.4** Select your project
- [ ] **5.5** Go to Authentication → URL Configuration
- [ ] **5.6** Add Redirect URLs:
  - [ ] `https://your-frontend.vercel.app/`
  - [ ] `https://your-frontend.vercel.app/records` (if needed)

### Update Backend Environment
- [ ] **5.7** Go to your backend Vercel project
- [ ] **5.8** Settings → Environment Variables
- [ ] **5.9** Update `FRONTEND_URL` to:
  `https://your-frontend.vercel.app`

- [ ] **5.10** Go to Deployments → Latest → Click "Redeploy"
  ✅ Wait for redeploy to complete

## PHASE 6: End-to-End Testing 🧪

### Full Application Test
- [ ] **6.1** Open frontend in browser:
  `https://your-frontend.vercel.app`

- [ ] **6.2** Open DevTools (F12)
- [ ] **6.3** Go to Network tab
- [ ] **6.4** Try to login with admin credentials
  ✅ Should see request to `/api/auth` endpoint
  ✅ Response should succeed or show clear error

- [ ] **6.5** Check for CORS errors in Console
  ✅ Should NOT see "blocked by CORS policy"

- [ ] **6.6** If CORS error appears:
  - [ ] Verify backend/index.js has correct CORS
  - [ ] Re-check that `vercel.app` is included
  - [ ] Wait for backend redeploy to complete
  - [ ] Hard refresh frontend (Ctrl+Shift+R)

### Feature Testing
- [ ] **6.7** Test login:
  - [ ] ✅ Can login with valid credentials
  - [ ] ✅ Shows error message for invalid credentials
  - [ ] ✅ Redirects to dashboard after login

- [ ] **6.8** Test records page (if accessed):
  - [ ] ✅ Can view insurance policies
  - [ ] ✅ Can create/edit records
  - [ ] ✅ Data saves to Supabase

- [ ] **6.9** Test file operations (if available):
  - [ ] ✅ Can download PDF
  - [ ] ✅ Can export to Excel
  - [ ] ✅ Can upload files

### Browser & Device Testing
- [ ] **6.10** Test on different browsers:
  - [ ] Chrome
  - [ ] Firefox
  - [ ] Safari (if on Mac)
  - [ ] Edge

- [ ] **6.11** Test on mobile (if possible):
  - [ ] Visit on phone/tablet
  - [ ] ✅ Should be responsive
  - [ ] ✅ Login should work

## PHASE 7: Troubleshooting 🔧

### If Login Fails

**Error: "Cannot POST /api/auth/login"**
- [ ] Backend not running
  - Check Vercel deployment is successful
  - Check backend logs in Vercel dashboard

**Error: "Failed to fetch"**
- [ ] Frontend can't reach backend
  - Verify REACT_APP_API_URL in frontend .env
  - Verify backend URL is correct and accessible
  - Check CORS settings in backend

**Error: "Invalid credentials"**
- [ ] No admin account in database
  - [ ] Go to Supabase SQL Editor
  - [ ] Run: `SELECT * FROM admin_accounts;`
  - [ ] If empty, insert test account:
    ```sql
    INSERT INTO admin_accounts (username, password) 
    VALUES ('admin', 'password123');
    ```

### If Frontend is Blank

**Error: "Cannot find module" or "Failed to compile"**
- [ ] Build failed
  - [ ] Check Vercel deployment logs
  - [ ] Run locally: `cd frontend && npm run build`
  - [ ] Fix any errors in code
  - [ ] Push to GitHub: `git push`

**Error: Screen is white, no content**
- [ ] Check browser console for JavaScript errors
- [ ] Verify all dependencies installed: `npm install`
- [ ] Check `REACT_APP_API_URL` is set in Vercel env vars

### If Database Errors Occur

**Error: "Connection failed" or "Database error"**
- [ ] Verify SUPABASE_URL and SUPABASE_KEY
- [ ] Check Supabase project status
- [ ] Verify tables exist in Supabase:
  - [ ] Go to Supabase → Table Editor
  - [ ] Should see `admin_accounts` and `insurance_policies`

### Getting Logs

**Backend Logs:**
1. Go to https://vercel.com/dashboard
2. Select backend project
3. Click "Deployments"
4. Click latest deployment
5. Scroll down to see real-time logs

**Frontend Build Logs:**
1. Go to https://vercel.com/dashboard
2. Select frontend project
3. Click "Deployments"
4. Click latest deployment
5. Check "Build Logs" tab

**Supabase Logs:**
1. Go to https://app.supabase.com
2. Select project
3. Go to Logs (database logs)
4. Look for connection errors or query failures

## PHASE 8: Post-Deployment (Optional) 🎉

- [ ] **8.1** Enable Vercel Web Analytics (optional)
- [ ] **8.2** Set up custom domain (optional)
- [ ] **8.3** Enable Supabase backups (recommended)
- [ ] **8.4** Test monitoring and logs
- [ ] **8.5** Create production backup

---

## Quick Links Reference

| Service | Link |
|---------|------|
| GitHub | https://github.com |
| Vercel Dashboard | https://vercel.com/dashboard |
| Supabase Dashboard | https://app.supabase.com |
| Vercel Docs | https://vercel.com/docs |
| Supabase Docs | https://supabase.com/docs |

---

## Contact for Issues

- **Vercel Support**: https://vercel.com/support
- **Supabase Support**: https://supabase.com/docs
- **GitHub Help**: https://github.com/contact

---

**Important Notes:**

1. **Always commit changes before deploying**: `git push` triggers auto-deploy
2. **Environment variables are case-sensitive**: Match exactly
3. **CORS is critical**: Frontend domain must be allowed in backend
4. **Vercel auto-redeploys**: After each git push, wait 1-2 minutes for new deployment
5. **Browser cache can cause issues**: Use Ctrl+Shift+R to hard refresh

---

**Status**: Ready to Start Deployment ✅

Good luck! You've got this! 🚀
