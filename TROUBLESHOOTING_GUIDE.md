# Deployment Troubleshooting Guide

## Quick Diagnosis

### Step 1: Determine What's Not Working
- [ ] **Frontend not loading at all** → Jump to [#frontend-blank-or-white-screen](#frontend-blank-or-white-screen)
- [ ] **Frontend loads but can't login** → Jump to [#login-failures](#login-failures)
- [ ] **CORS/Network errors in console** → Jump to [#cors-errors](#cors-errors)
- [ ] **Backend returns 500 error** → Jump to [#backend-500-errors](#backend-500-errors)
- [ ] **Database connection fails** → Jump to [#database-connection-issues](#database-connection-issues)

---

## Frontend: Blank or White Screen

### Cause 1: Build Failed
**Symptoms:**
- Page shows nothing
- Browser console shows `Cannot find module` errors
- Vercel deployment shows red ❌

**Fix:**
1. Check Vercel build logs:
   ```
   Vercel → Frontend Project → Deployments → Latest → Build Logs (tab)
   ```
2. Look for error messages (usually near bottom)
3. Common errors:
   - Missing dependency: `npm install [package-name]`
   - Import errors: Check file paths
   - Syntax errors: `npm run build` locally to test

**Steps:**
```powershell
# Test locally
cd frontend
npm install
npm run build

# Fix any errors shown
# Then push to GitHub
git add .
git commit -m "Fix build errors"
git push

# Vercel auto-redeploys - wait 2-3 minutes
```

### Cause 2: Wrong Environment Variable
**Symptoms:**
- Page loads but shows error about API
- Console shows "Cannot read property of undefined"

**Fix:**
1. Go to Vercel → Frontend Project → Settings → Environment Variables
2. Verify `REACT_APP_API_URL` is set
3. Make sure URL matches your backend Vercel URL exactly
4. Click "Redeploy" under Deployments

### Cause 3: JavaScript Runtime Error
**Symptoms:**
- Page partially loads then breaks
- Console shows red errors

**Fix:**
1. Open browser DevTools (F12)
2. Go to Console tab
3. Read the error message
4. Search for the error + "React" in Google
5. Fix in code, push to GitHub

---

## Login Failures

### Error: "Cannot POST /api/auth/login"

**Cause:** Backend not responding

**Fix:**
1. Test if backend is accessible:
   ```
   Visit: https://your-backend.vercel.app/api/health
   Should see: {"status": "ok"} or similar
   ```

2. If not accessible:
   - Check Vercel backend deployment is complete (green ✅)
   - Check Vercel logs for errors
   - Verify backend environment variables are correct

3. If backend responds but login still fails:
   - Check `REACT_APP_API_URL` in frontend .env vars (Vercel)
   - Make sure it matches your actual backend URL
   - Hard refresh browser: Ctrl+Shift+R

### Error: "Failed to fetch"

**Cause:** Frontend can't reach backend (usually CORS or network)

**Fix:**
1. Check CORS error in console:
   - Look for: "blocked by CORS policy"
   - If present → go to [#cors-errors](#cors-errors)

2. If no CORS error, check network:
   ```powershell
   # Can you ping the backend?
   # Open browser and visit backend URL directly
   https://your-backend.vercel.app/api/health
   ```

3. If backend URL doesn't work:
   - Verify URL is correct
   - Check Vercel deployment succeeded
   - Verify environment variables in Vercel

### Error: "Invalid credentials" or "Login failed"

**Cause:** Either wrong credentials or database issue

**Fix:**

**Option A: Admin account doesn't exist**
```sql
-- Go to Supabase → SQL Editor
-- Check if accounts exist
SELECT * FROM admin_accounts;

-- If no results, insert a test account
INSERT INTO admin_accounts (username, password) 
VALUES ('admin', 'password123');
```

**Option B: Wrong password**
- Try different credentials
- Reset password if possible

**Option C: Database connection broken**
- Check Supabase is accessible: https://app.supabase.com
- Verify SUPABASE_URL and SUPABASE_KEY in backend .env vars
- Check Supabase project status

---

## CORS Errors

### Symptoms
- Browser console shows: `"Access to XMLHttpRequest at 'https://...' from origin 'https://...' has been blocked by CORS policy"`
- Network tab shows failed requests to backend
- Login never even attempts to hit backend

### Why This Happens
The backend is rejecting requests from your frontend domain. The backend's CORS configuration doesn't list your frontend URL.

### Fix

**Step 1: Update Backend Code**

Edit `backend/index.js` - update the CORS section:

```javascript
app.use(cors({
  origin: function (origin, callback) {
    // Allow requests with no origin
    if (!origin) return callback(null, true);
    
    // Development: Allow localhost
    if (origin.includes('localhost') || origin.includes('127.0.0.1')) {
      return callback(null, true);
    }
    
    // Production: Allow all Vercel domains
    if (origin.includes('vercel.app')) {
      return callback(null, true);
    }
    
    // Optional: Allow specific domain
    if (origin === 'https://your-custom-domain.com') {
      return callback(null, true);
    }
    
    // Reject others
    callback(new Error('Not allowed by CORS'));
  },
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
  optionsSuccessStatus: 200
}));
```

**Step 2: Deploy**
```powershell
git add backend/index.js
git commit -m "Fix CORS for production Vercel domains"
git push
# Vercel auto-redeploys - wait 1-2 minutes
```

**Step 3: Test**
1. Go to frontend
2. Hard refresh: Ctrl+Shift+R
3. Try login again
4. Open DevTools (F12)
5. Go to Console tab
6. Should NOT see CORS error anymore

### Still Getting CORS Error?

**Check these:**
1. Did you wait for Vercel redeploy? (watch Deployments)
2. Did you hard refresh browser? (not just F5)
3. Is your frontend URL actually a vercel.app domain?
4. If custom domain: Is it included in CORS exceptions?

---

## Backend: 500 Errors

### Cause 1: Supabase Connection Failed

**Symptoms:**
- Backend returns 500 error
- Error message mentions "Supabase" or "database"
- Vercel logs show connection errors

**Fix:**
1. Verify credentials:
   ```
   Vercel → Backend Project → Settings → Environment Variables
   - SUPABASE_URL: Should be https://xxx.supabase.co
   - SUPABASE_KEY: Should be a long string (your anon key)
   ```

2. Get correct values:
   ```
   https://app.supabase.com → Select project
   → Settings → API
   → Copy "Project URL" and "Anon public key"
   ```

3. Update in Vercel if different

4. Click "Redeploy" under Deployments

### Cause 2: Missing Environment Variables

**Symptoms:**
- Backend logs show: "Missing SUPABASE_URL" or "Missing SUPABASE_KEY"
- Requests fail immediately

**Fix:**
1. Go to Vercel → Backend Project → Settings → Environment Variables
2. Verify ALL these are set:
   - [ ] SUPABASE_URL
   - [ ] SUPABASE_KEY
   - [ ] NODE_ENV = production
3. Click "Redeploy"

### Cause 3: Route Not Found

**Symptoms:**
- Backend responds but returns 404
- Error: "Cannot POST /api/auth/login"

**Fix:**
1. Check routes are defined in `backend/index.js`:
   ```javascript
   app.use('/api/auth', authRoutes);
   app.use('/api/policies', policiesRouter);
   ```

2. Verify route file exists: `backend/src/routes/auth.js`

3. If missing, add the route file back

4. Push to GitHub and wait for redeploy

---

## Database Connection Issues

### Symptoms
- Queries fail (can't save/load data)
- Error: "Connection failed" or "timeout"
- Dashboard loads but actions don't work

### Fix

**Step 1: Verify Supabase Project**
```
https://app.supabase.com
→ Select your project
→ Check Status (should be "Active")
```

**Step 2: Verify Tables Exist**
```
Supabase → SQL Editor
→ Run: SELECT * FROM admin_accounts LIMIT 1;
→ Should return data or "0 rows"
→ If error: Tables missing, need to create them
```

**Step 3: Check Credentials**
```
Backend environment variables in Vercel:
- SUPABASE_URL matches project URL exactly
- SUPABASE_KEY is the "Anon public key" (NOT the service key)
```

**Step 4: Test Database Directly**
```
Supabase → SQL Editor
→ Simple test query:
   SELECT COUNT(*) as table_count 
   FROM information_schema.tables 
   WHERE table_schema = 'public';

→ Should return at least "2" (your tables)
```

**Step 5: If Still Failing**
1. Check Supabase status: https://status.supabase.com
2. Look for maintenance or outages
3. If all green, contact Supabase support

---

## Authentication Issues

### Issue: Login Page Doesn't Appear

**Symptoms:**
- Frontend loads
- Instead of login page, see blank page or dashboard

**Fix:**
1. Check your routes are correct in `frontend/src/App.jsx`
2. Verify login component exists: `frontend/src/components/auth/login.jsx`
3. Might be a routing issue - check `react-router-dom` setup

### Issue: Can't Logout

**Symptoms:**
- Login works
- No logout button or logout fails

**Fix:**
1. Check logout is implemented in your component
2. Usually requires clearing session/token storage
3. Update authentication logic if needed

---

## Performance Issues

### Problem: Slow Loading

**Symptoms:**
- Frontend takes 10+ seconds to load
- Dashboard very sluggish

**Fix:**

**Quick wins:**
1. Enable Vercel cache:
   ```
   Vercel → Project → Settings → Build Cache
   → Enable "Vercel managed" or "GitHub" cache
   ```

2. Optimize images:
   - Compress images before uploading
   - Use modern formats (WebP)

3. Check database:
   - Are queries slow?
   - Add indexes to frequently queried columns

**Database optimization:**
```sql
-- Add indexes to speed up queries
CREATE INDEX idx_admin_username ON admin_accounts(username);
CREATE INDEX idx_policies_coc ON insurance_policies(coc_number);
CREATE INDEX idx_policies_deleted ON insurance_policies(is_deleted);
```

### Problem: Intermittent Failures

**Symptoms:**
- Works sometimes, fails other times
- Timeouts that go away

**Fix:**
1. Check Supabase database connections
2. May be hitting connection limit
3. Upgrade Supabase plan if needed
4. Implement connection pooling in backend

---

## How to Read Logs

### Vercel Logs

1. Go to https://vercel.com/dashboard
2. Select project (frontend or backend)
3. Click "Deployments"
4. Click the deployment (green checkmark or red X)
5. **Real-time logs**: Scroll down, watch output as it deploys
6. **Build logs**: Click "Build Logs" tab after deployment

**What to look for:**
- Is it deploying? (blue progress bar)
- Did it succeed? (green ✅ or red ❌)
- What error message appears?

### Supabase Logs

1. Go to https://app.supabase.com
2. Select project
3. Go to "Database" or "Logs" section
4. Look for error messages
5. Check query execution times

### Browser Logs

1. Open website in browser
2. Press F12 (DevTools)
3. Click "Console" tab
4. Look for red ❌ errors
5. Click on error to see details

---

## Step-by-Step: "It's All Broken" Recovery

If everything is failing, follow this to find the issue:

```
1. Frontend blank/error?
   → Check DevTools Console (F12)
   → Check Vercel build logs
   
2. Frontend loads but can't login?
   → Check Network tab in DevTools
   → Look for failed requests
   
3. See CORS error?
   → Update backend CORS
   → Push to GitHub
   → Wait for Vercel redeploy
   
4. No CORS error but still fails?
   → Verify REACT_APP_API_URL in Vercel
   → Verify backend is actually running
   → Test backend health endpoint
   
5. Backend health endpoint fails?
   → Check Vercel backend deployment logs
   → Verify SUPABASE_URL and SUPABASE_KEY
   → Check Supabase project is accessible
   
6. Everything looks right but still fails?
   → Hard refresh browser (Ctrl+Shift+R)
   → Clear browser cache
   → Try incognito/private mode
   → Try different browser
```

---

## Useful Commands

```powershell
# Check git status
git status

# Add changes
git add .

# Commit and push
git commit -m "Description"
git push

# Check backend locally
cd backend
npm run dev
# Then visit http://localhost:5000/api/health

# Check frontend locally
cd frontend
npm start
# Should open http://localhost:3000

# Test backend connection
curl https://your-backend.vercel.app/api/health
```

---

## Get Help

If stuck and can't find answer:

1. **Check error message** - Google it with "React" or "Node.js" appended
2. **Read logs** - Often error messages give solutions
3. **Check official docs**:
   - Vercel: https://vercel.com/docs
   - Supabase: https://supabase.com/docs
   - React: https://react.dev
4. **Community**: Stackoverflow, Reddit r/reactjs, GitHub discussions

---

**Remember:** Most deployment issues are one of these:
1. ❌ Credentials wrong (SUPABASE_URL, SUPABASE_KEY)
2. ❌ CORS not configured properly
3. ❌ Environment variables not set on Vercel
4. ❌ Backend/frontend URLs don't match
5. ❌ Forgot to wait for Vercel to redeploy
6. ❌ Browser cache needs clearing

Check these first before panicking!

Good luck! 🚀
