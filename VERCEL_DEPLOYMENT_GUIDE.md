# Complete Vercel Deployment Guide - Motor Insurance Application

This is a comprehensive beginner-to-production guide for deploying your Motor Insurance application to Vercel with Supabase backend integration.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Phase 1: GitHub Setup](#phase-1-github-setup)
3. [Phase 2: Prepare Project for Deployment](#phase-2-prepare-project-for-deployment)
4. [Phase 3: Deploy Backend to Vercel](#phase-3-deploy-backend-to-vercel)
5. [Phase 4: Deploy Frontend to Vercel](#phase-4-deploy-frontend-to-vercel)
6. [Phase 5: Configure Supabase](#phase-5-configure-supabase)
7. [Phase 6: Test & Troubleshoot](#phase-6-test--troubleshoot)

---

## Prerequisites

Before starting, ensure you have:
- ✅ Node.js 16+ installed on your machine
- ✅ Git installed
- ✅ GitHub account (free at https://github.com)
- ✅ Vercel account (free at https://vercel.com, sign up with GitHub)
- ✅ Supabase project already created with tables set up
- ✅ Your Supabase URL and API keys ready

---

## Phase 1: GitHub Setup

### Step 1.1: Create a New Repository on GitHub

1. Go to https://github.com/new
2. Enter repository name: `Alpha-Insurance`
3. Choose "Public" (you can change later)
4. Do NOT initialize with README, .gitignore, or license (we already have code)
5. Click "Create repository"

### Step 1.2: Push Your Code to GitHub

Run these commands in your workspace root (`C:\Users\USER\Desktop\Website`):

```powershell
# Add the GitHub remote
git remote add origin https://github.com/YOUR-USERNAME/Alpha-Insurance.git

# Rename branch to main (if not already)
git branch -M main

# Push all code to GitHub
git push -u origin main
```

**Replace `YOUR-USERNAME`** with your actual GitHub username.

If you get an authentication error:
- GitHub has deprecated password authentication
- Use a **Personal Access Token** instead:
  1. Go to https://github.com/settings/tokens
  2. Click "Generate new token"
  3. Select scopes: `repo`, `workflow`
  4. Copy the token
  5. When git asks for password, paste the token

### Step 1.3: Verify Code is on GitHub

Visit `https://github.com/YOUR-USERNAME/Alpha-Insurance` and verify you see your code.

---

## Phase 2: Prepare Project for Deployment

### Step 2.1: Create Environment Files

Your backend needs a `.env` file for production. Create it:

**File: `backend/.env`**
```env
# Supabase Configuration
SUPABASE_URL=https://YOUR-PROJECT-ID.supabase.co
SUPABASE_KEY=YOUR_ANON_PUBLIC_KEY_HERE

# Server Configuration
PORT=5000
NODE_ENV=development

# CORS - will be updated after frontend is deployed
FRONTEND_URL=http://localhost:3000
```

**File: `frontend/.env`**
```env
# Backend API URL (will be updated after backend deployment)
REACT_APP_API_URL=http://localhost:5000
```

### Step 2.2: Update Backend CORS Configuration

Your `backend/index.js` already has flexible CORS. After you get your Vercel URLs, you'll update it to:

```javascript
origin: function (origin, callback) {
  if (!origin) return callback(null, true);
  
  // Development
  if (origin.includes('localhost')) return callback(null, true);
  
  // Production - update with your actual domain
  if (origin.includes('alpha-insurance-frontend.vercel.app')) {
    return callback(null, true);
  }
  
  callback(new Error('Not allowed by CORS'));
}
```

### Step 2.3: Verify Build Configuration

Your Vercel config files are already correct:

**Backend (`backend/vercel.json`):**
- ✅ Uses Node.js runtime
- ✅ Routes all requests to index.js
- No changes needed

**Frontend (`frontend/vercel.json`):**
- ✅ Build command is set to `npm run build`
- ✅ Output directory is `build`
- ✅ Framework is Create React App
- No changes needed

### Step 2.4: Test Local Development

Before deploying, ensure everything works locally:

```powershell
# Terminal 1: Backend
cd backend
npm install
# Create .env file with Supabase credentials
npm run dev
# Should see: "Motor Insurance API running on port 5000"

# Terminal 2: Frontend
cd frontend
npm install
npm start
# Should open http://localhost:3000 in browser

# Test: Login at http://localhost:3000
```

---

## Phase 3: Deploy Backend to Vercel

### Step 3.1: Connect Backend Repository to Vercel

1. Go to https://vercel.com/dashboard
2. Click "Add New" → "Project"
3. Select your GitHub repository `Alpha-Insurance`
4. Click "Import"

### Step 3.2: Configure Backend Project

1. **Project Name**: `alpha-insurance-backend` (or your choice)
2. **Framework Preset**: Select "Other" (it's Node.js but Vercel will detect it)
3. **Root Directory**: Click "Edit" and select `backend`
4. Keep other defaults
5. Click "Configure Project Settings" (or skip for now)

### Step 3.3: Add Backend Environment Variables

1. In the deployment screen, click "Environment Variables"
2. Add these variables (use values from your Supabase dashboard):

| Variable | Value | Environment |
|----------|-------|-------------|
| `SUPABASE_URL` | `https://YOUR-PROJECT-ID.supabase.co` | Production |
| `SUPABASE_KEY` | Your Anon Public Key from Supabase | Production |
| `NODE_ENV` | `production` | Production |
| `FRONTEND_URL` | (fill after frontend deploys) | Production |

**To find Supabase credentials:**
1. Go to https://app.supabase.com
2. Select your project
3. Go to Settings → API
4. Copy "Project URL" and "Anon public key"

### Step 3.4: Deploy

1. Click "Deploy"
2. Wait for deployment to complete (should take 1-2 minutes)
3. Note your backend URL: `https://alpha-insurance-backend-XXXX.vercel.app`

### Step 3.5: Test Backend Deployment

Once deployed, test it:
- Visit: `https://your-backend-url.vercel.app/api/health`
- Should see: `{"status": "ok"}` (or similar response)

If you get errors, check:
- Vercel Logs: Click "Deployments" tab in Vercel dashboard
- SUPABASE_URL and SUPABASE_KEY are correct
- Supabase project is accessible (check Supabase status)

---

## Phase 4: Deploy Frontend to Vercel

### Step 4.1: Create Frontend Vercel Project

1. Go to https://vercel.com/dashboard
2. Click "Add New" → "Project"
3. Select your GitHub repository `Alpha-Insurance` again
4. Click "Import"

### Step 4.2: Configure Frontend Project

1. **Project Name**: `alpha-insurance-frontend` (or your choice)
2. **Framework Preset**: Select "Create React App"
3. **Root Directory**: Click "Edit" and select `frontend`
4. Keep other defaults

### Step 4.3: Add Frontend Environment Variables

1. Click "Environment Variables"
2. Add this variable:

| Variable | Value | Environment |
|----------|-------|-------------|
| `REACT_APP_API_URL` | Your backend Vercel URL from Phase 3 | Production |

Example: `https://alpha-insurance-backend-XXXX.vercel.app`

### Step 4.4: Deploy

1. Click "Deploy"
2. Wait for build to complete (takes 2-3 minutes)
3. Note your frontend URL: `https://alpha-insurance-frontend-XXXX.vercel.app`

### Step 4.5: Test Frontend Deployment

1. Visit your frontend URL in browser
2. You should see the login page
3. Try logging in with your admin credentials
4. If login fails, check browser console (F12) for error messages

---

## Phase 5: Configure Supabase

### Step 5.1: Update Backend CORS for Production

Now that you have your Vercel URLs, update `backend/index.js`:

```javascript
origin: function (origin, callback) {
  if (!origin) return callback(null, true);
  
  // Development
  if (origin.includes('localhost')) return callback(null, true);
  
  // Production
  if (origin.includes('vercel.app')) {
    return callback(null, true);
  }
  
  // Optional: specific domain
  if (origin === 'https://your-custom-domain.com') {
    return callback(null, true);
  }
  
  callback(new Error('Not allowed by CORS'));
}
```

Then:
```powershell
git add .
git commit -m "Update CORS for production Vercel domains"
git push
```

Vercel will auto-redeploy!

### Step 5.2: Configure Supabase Authentication Settings

1. Go to https://app.supabase.com
2. Select your project
3. Go to **Authentication** → **URL Configuration**
4. Under "Redirect URLs", add:
   - `https://your-frontend-url.vercel.app/`
   - `https://your-custom-domain.com/` (if using one)

### Step 5.3: Enable RLS (Row Level Security) - Optional but Recommended

For production security:

1. Go to **SQL Editor**
2. Create a new query and run:

```sql
-- Enable RLS on tables
ALTER TABLE insurance_policies ENABLE ROW LEVEL SECURITY;
ALTER TABLE admin_accounts ENABLE ROW LEVEL SECURITY;

-- Allow public read on policies (adjust as needed)
CREATE POLICY "Public read access on policies"
ON insurance_policies FOR SELECT
USING (true);

-- Allow authenticated users to manage policies
CREATE POLICY "Authenticated users can manage policies"
ON insurance_policies FOR ALL
USING (auth.role() = 'authenticated');
```

### Step 5.4: Update Backend Environment Variables on Vercel

Return to Vercel and update the `FRONTEND_URL` variable:

1. Go to https://vercel.com/dashboard
2. Select your backend project
3. Go to **Settings** → **Environment Variables**
4. Update `FRONTEND_URL` to your frontend Vercel URL
5. Click "Save"
6. Go to **Deployments** and click "Redeploy" on the latest deployment

---

## Phase 6: Test & Troubleshoot

### Step 6.1: Full End-to-End Test

1. Open your frontend URL in browser: `https://your-frontend-url.vercel.app`
2. Open Developer Console (F12)
3. Go to **Network** tab
4. Try to login with admin credentials
5. Watch the network requests to `api/auth` endpoint
6. Check for errors in **Console** tab

### Step 6.2: Common Issues & Solutions

#### Issue: "Failed to fetch" or Network Error

**Problem**: Frontend can't reach backend

**Solution**:
1. Check backend URL in frontend .env (must be exact)
2. Verify backend is deployed and accessible
3. Check CORS configuration in backend/index.js
4. Test backend URL directly: `https://your-backend.vercel.app/api/health`

#### Issue: "CORS error" or "blocked by CORS policy"

**Problem**: Backend CORS doesn't allow frontend domain

**Solution**:
1. Update `backend/index.js` origin settings
2. Ensure `origin.includes('vercel.app')` is present
3. Push changes: `git push`
4. Wait for Vercel to redeploy (auto-redeploy)

#### Issue: Login fails with "Invalid credentials"

**Problem**: No admin accounts in database

**Solution**:
1. Go to Supabase SQL Editor
2. Insert admin account:
```sql
INSERT INTO admin_accounts (username, password) 
VALUES ('admin', 'password123');
```
(Use your actual credentials)

3. Try login again on frontend

#### Issue: Blank page or "Cannot find module" errors

**Problem**: Frontend build failed

**Solution**:
1. Check Vercel deployment logs:
   - Go to your frontend project
   - Click **Deployments**
   - Click latest deployment
   - Scroll to see build logs
2. Fix error locally:
   ```powershell
   cd frontend
   npm run build
   ```
3. Push to GitHub: `git push`
4. Vercel will auto-redeploy

#### Issue: Database queries not working

**Problem**: Supabase connection failed

**Solution**:
1. Verify SUPABASE_URL and SUPABASE_KEY in Vercel env vars
2. Check Supabase status: https://status.supabase.com
3. Test connection locally in backend
4. Check Supabase logs in dashboard

---

## Phase 7: Post-Deployment (Optional but Recommended)

### Enable Analytics

1. **Vercel Analytics**:
   - Go to your project Settings
   - Enable Web Analytics
   - Install analytics middleware

2. **Supabase Monitoring**:
   - Go to Supabase dashboard
   - Review API usage and query performance

### Set Up Custom Domain (Optional)

**For Frontend:**
1. In Vercel project, go to Settings → Domains
2. Add your custom domain
3. Update DNS records at your domain registrar

**For Supabase:**
1. Go to Supabase Settings → Custom Domains
2. Add domain
3. Update DNS records

### Enable Logging

**Backend Logging:**
Add to `backend/index.js`:
```javascript
app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} - ${req.method} ${req.path}`);
  next();
});
```

### Set Up Backups

**Supabase Backups:**
1. Go to Supabase dashboard
2. Settings → Backups
3. Enable automatic daily backups (paid plans)

---

## Quick Reference: Commands

### Deploy Changes After Code Updates

```powershell
# From workspace root
git add .
git commit -m "Description of changes"
git push origin main
```

Vercel automatically redeploys on every push!

### View Deployment Logs

1. Go to https://vercel.com/dashboard
2. Select your project
3. Click **Deployments**
4. Click the deployment to view real-time logs

### Rollback to Previous Deployment

1. Go to **Deployments**
2. Find previous working version
3. Click **...** → **Promote to Production**

---

## Environment Variables Reference

### Backend Production (.env)

```env
# Required
SUPABASE_URL=https://YOUR-PROJECT.supabase.co
SUPABASE_KEY=YOUR_ANON_KEY

# Recommended
NODE_ENV=production
PORT=5000
FRONTEND_URL=https://your-frontend.vercel.app

# Optional - add later
LOG_LEVEL=info
DATABASE_POOL_SIZE=20
```

### Frontend Production (.env)

```env
# Required
REACT_APP_API_URL=https://your-backend.vercel.app

# Optional
REACT_APP_DEBUG=false
REACT_APP_VERSION=1.0.0
```

---

## Success Checklist

Before considering deployment complete:

- [ ] GitHub repository created and all code pushed
- [ ] Backend deployed to Vercel (test at `/api/health`)
- [ ] Frontend deployed to Vercel (sees login page)
- [ ] Environment variables set on Vercel
- [ ] Login works with admin credentials
- [ ] Can view/manage insurance policies
- [ ] No console errors when interacting with app
- [ ] Supabase CORS and authentication configured
- [ ] Backend CORS updated for production domain

---

## Getting Help

| Issue | Resource |
|-------|----------|
| Vercel issues | https://vercel.com/support |
| Supabase issues | https://supabase.com/docs |
| GitHub issues | https://github.com/contact |
| React issues | https://react.dev |

---

## Next Steps After Deployment

1. **Monitor Performance**: Check Vercel Analytics weekly
2. **Database Optimization**: Add indexes (see DEPLOYMENT_GUIDE.md)
3. **Security**: 
   - Restrict RLS policies to specific roles
   - Use signing key for JWT authentication
   - Enable HTTPS (Vercel does this by default)
4. **Custom Domain**: Point domain to Vercel and Supabase
5. **CI/CD Improvements**: Set up branch protection and auto-deployments
6. **User Management**: Build admin panel for creating user accounts

---

**Last Updated**: February 13, 2026
