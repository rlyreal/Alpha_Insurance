# Quick Deployment Reference Card

## 30-Second Overview

1. **Push to GitHub** ← You're here
2. **Deploy Backend** to Vercel (5 min)
3. **Deploy Frontend** to Vercel (5 min)
4. **Connect to Supabase** (2 min)
5. **Test Everything** (5 min)

**Total time: ~20 minutes**

---

## Step-by-Step (Executive Version)

### 1️⃣ GitHub (Already Done ✅)
```powershell
git remote add origin https://github.com/YOUR-USERNAME/Alpha-Insurance.git
git branch -M main
git push -u origin main
```

### 2️⃣ Deploy Backend
1. Go to https://vercel.com/dashboard
2. New Project → Select `Alpha-Insurance` → Import
3. Name: `alpha-insurance-backend`
4. Root Directory: `backend`
5. Add Environment Variables:
   - `SUPABASE_URL` = https://xxx.supabase.co
   - `SUPABASE_KEY` = your_anon_key
   - `NODE_ENV` = production
6. Deploy
7. **Save the URL**: https://alpha-insurance-backend-XXXX.vercel.app

### 3️⃣ Deploy Frontend
1. Go to https://vercel.com/dashboard
2. New Project → Select `Alpha-Insurance` → Import (again)
3. Name: `alpha-insurance-frontend`
4. Root Directory: `frontend`
5. Framework: Create React App
6. Add Environment Variables:
   - `REACT_APP_API_URL` = https://alpha-insurance-backend-XXXX.vercel.app
7. Deploy
8. **Save the URL**: https://alpha-insurance-frontend-XXXX.vercel.app

### 4️⃣ Connect Supabase
1. Update `backend/index.js` CORS to include `vercel.app`:
```javascript
if (origin.includes('vercel.app')) {
  return callback(null, true);
}
```

2. Push to GitHub:
```powershell
git add backend/index.js
git commit -m "Update CORS for production"
git push
```
Vercel auto-redeploys!

3. Go to Supabase → Authentication → URL Configuration
4. Add redirect URLs:
   - https://your-frontend.vercel.app/
   - https://your-frontend.vercel.app/records

### 5️⃣ Test
- Visit frontend URL
- Try login
- Watch browser Console (F12) for errors
- Done! 🎉

---

## Environment Variables Needed

### Backend (Vercel Settings)
| Variable | Example |
|----------|---------|
| SUPABASE_URL | https://abc123.supabase.co |
| SUPABASE_KEY | eyJhbGc... |
| NODE_ENV | production |
| FRONTEND_URL | https://your-frontend.vercel.app |

### Frontend (Vercel Settings)
| Variable | Example |
|----------|---------|
| REACT_APP_API_URL | https://alpha-insurance-backend-xxx.vercel.app |

---

## Find Your Credentials

**Supabase Project URL & Key:**
1. https://app.supabase.com
2. Select your project
3. Settings → API
4. Copy "Project URL" and "Anon public key"

**GitHub:**
Your new repo: https://github.com/YOUR-USERNAME/Alpha-Insurance

**Vercel Project URLs:**
- Shown after deployment
- Also in Project Settings → Domains

---

## If Something Goes Wrong

| Problem | Solution |
|---------|----------|
| CORS error | Update `backend/index.js`, push to GitHub |
| Blank page | Check Vercel build logs for errors |
| Login fails | Verify REACT_APP_API_URL, restart browser |
| Backend error | Check SUPABASE_URL and SUPABASE_KEY |
| Can't push to GitHub | Use Personal Access Token instead of password |

**Full troubleshooting**: See `TROUBLESHOOTING_GUIDE.md`

---

## Auto-Redeploy After Code Changes

After any change:
```powershell
git add .
git commit -m "Description"
git push
# Vercel automatically redeploys (1-2 min)
```

**No manual deployment needed!** Just push to GitHub.

---

## Important Notes ⚠️

- ✅ Keep `.env` files LOCAL ONLY (never push to GitHub)
- ✅ Use Personal Access Token for GitHub auth (not password)
- ✅ Always wait for Vercel redeploy to complete
- ✅ CORS is critical - must include frontend domain
- ✅ Hard refresh browser (Ctrl+Shift+R) to clear cache
- ✅ Credentials are case-sensitive

---

## Useful Links

- **Vercel Dashboard**: https://vercel.com/dashboard
- **Supabase Dashboard**: https://app.supabase.com
- **GitHub Repo**: https://github.com/YOUR-USERNAME/Alpha-Insurance
- **Vercel Docs**: https://vercel.com/docs
- **Supabase Docs**: https://supabase.com/docs

---

## Support Resources

- **Vercel Issues**: https://vercel.com/support
- **Supabase Issues**: https://supabase.com/support or Discord
- **GitHub Issues**: https://github.com/contact
- **React Questions**: https://react.dev

---

**You've got this!** Feel free to refer back to `VERCEL_DEPLOYMENT_GUIDE.md` for detailed steps. 🚀
