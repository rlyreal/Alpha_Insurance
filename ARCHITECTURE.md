# Deployment Architecture & Data Flow

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          THE INTERNET                            │
└─────────────────────────────────────────────────────────────────┘
                              ↑ ↓
                    (HTTPS/SSL Secure)
                              
        ┌─────────────────────────────────────────┐
        │        YOUR USERS' BROWSERS             │
        │ (Chrome, Safari, Firefox, etc.)         │
        └──────────────┬──────────────────────────┘
                       │
       ┌───────────────┴───────────────┐
       │                               │
       ▼                               ▼
┌─────────────────────────┐   ┌──────────────────────┐
│   FRONTEND (React)      │   │  .env (Vercel)       │
│   Vercel Hosting        │   │  REACT_APP_API_URL   │
│                         │   └──────────────────────┘
│ ~/frontend-XXXX.        │
│ vercel.app              │
│                         │
│ ✓ Login page            │
│ ✓ Dashboard             │
│ ✓ Records management    │
├─────────────────────────┤
│  Routes to Backend →    │
└──────────┬──────────────┘
           │
           │ (HTTP Request)
           │ /api/auth/login
           │ /api/policies
           │
    ┌──────▼──────┐
    │   CORS      │  CORS Check:
    │ Validation  │  ✓ Allow vercel.app domains
    │             │  ✓ Allow localhost (dev)
    └──────┬──────┘
           │
           ▼
┌───────────────────────────────────┐
│   BACKEND (Node.js + Express)     │
│   Vercel Hosting                  │
│                                   │
│ ~/backend-XXXX.vercel.app         │
│                                   │
│ Routes:                           │
│ ✓ /api/auth/login                │
│ ✓ /api/auth/logout               │
│ ✓ /api/policies (CRUD)            │
│ ✓ /api/health                     │
│                                   │
├───────────────────────────────────┤
│ .env (Vercel)                     │
│ SUPABASE_URL                      │
│ SUPABASE_KEY                      │
│ FRONTEND_URL (for CORS)           │
└───────┬─────────────────────────┬─┘
        │                         │
        │ (HTTPS Secure)          │
        │                         │
        ▼                         ▼
┌─────────────────────┐  ┌──────────────────────┐
│   SUPABASE          │  │   DATA FLOW          │
│   PostgreSQL DB     │  │                      │
│                     │  │ 1. User submits form │
│ Tables:             │  │ 2. Frontend sends    │
│ ✓ admin_accounts    │  │    POST request      │
│ ✓ insurance_policies│  │ 3. Backend validates │
│ ✓ more...          │  │ 4. Supabase queries  │
│                     │  │ 5. Returns JSON to  │
│ Region:             │  │    frontend          │
│ South Asia (Mumbai) │  │ 6. Frontend displays │
│ ap-south-1          │  │    results to user   │
└─────────────────────┘  └──────────────────────┘
```

---

## Deployment Process Flow

```
┌─────────────────────────┐
│  Your Local Machine     │
│                         │
│ Code Files              │
│ └─ frontend/            │
│ └─ backend/             │
│ └─ .env (LOCAL ONLY)    │
└────────┬────────────────┘
         │ git push
         │
         ▼
┌──────────────────────────┐
│  GitHub Repository       │
│  rlyreal/Alpha-Insurance │
│  on main branch          │
└────────┬─────────────────┘
         │ Webhook trigger
         │
    ┌────┴────┐
    │          │
    ▼          ▼
┌─────────────────────────────────────────────┐
│  Vercel: Backend Deployment                 │
│  1. Detects code change on GitHub           │
│  2. Clones repository                       │
│  3. Installs npm packages                   │
│  4. Builds project                          │
│  5. Reads env vars: SUPABASE_URL, KEY, etc. │
│  6. Deploys to Vercel CDN                   │
│  7. Assigns URL (auto-generated domain)     │
│  8. Project API ready at /api/...           │
└────────────┬────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────┐
│  Vercel: Frontend Deployment                │
│  1. Detects code change on GitHub           │
│  2. Clones repository                       │
│  3. Installs npm packages                   │
│  4. Reads env vars: REACT_APP_API_URL       │
│  5. Builds React app: npm run build         │
│  6. Optimizes for production                │
│  7. Deploys static files to CDN             │
│  8. Assigns URL (auto-generated domain)     │
└────────────┬────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────┐
│  Supabase: Database                         │
│  1. Receives API connections                │
│  2. Authenticates with SUPABASE_KEY         │
│  3. Processes SQL queries                   │
│  4. Returns JSON responses                  │
│  5. Logs all activity                       │
└─────────────────────────────────────────────┘
```

---

## Request/Response Cycle (Example: User Login)

```
USER BROWSER                          BACKEND                      SUPABASE
    │                                   │                              │
    │ 1. Click Login Button             │                              │
    │                                   │                              │
    ├─────────────────────────────────>│                              │
    │  POST /api/auth/login             │                              │
    │  {username: "admin", ...}         │                              │
    │                                   │ 2. Validate Input            │
    │                                   │    Check CORS ✓              │
    │                                   │                              │
    │                                   │ 3. Query Database            │
    │                                   ├─────────────────────────────>│
    │                                   │  SELECT * FROM admin_accounts│
    │                                   │  WHERE username = 'admin'    │
    │                                   │                              │
    │                                   │ 4. Return User Data          │
    │                                   │<─────────────────────────────┤
    │                                   │                              │
    │                                   │ 5. Validate Password         │
    │                                   │    Check Match ✓             │
    │                                   │                              │
    │ 6. Return Success Response        │                              │
    │<─────────────────────────────────┤                              │
    │  {success: true, message: "..."}  │                              │
    │                                   │                              │
    │ 7. Redirect to Dashboard          │                              │
    │    (Display records, etc.)        │                              │
    │                                   │                              │
```

---

## Environment Variables Flow

```
┌─────────────────────────────────────────────────┐
│  BACKEND ENVIRONMENT VARIABLES (Vercel)         │
│  ─────────────────────────────────────────────  │
│  SUPABASE_URL = https://abc123.supabase.co     │
│  SUPABASE_KEY = eyJhbGciOiJIUzI1...            │
│  NODE_ENV = production                          │
│  PORT = 5000 (Vercel default)                   │
│  FRONTEND_URL = https://frontend-xxx.vercel.app│
└──────────────┬────────────────────────────────┘
               │ Used by backend/index.js
               │
        ┌──────┴───────┐
        │              │
        ▼              ▼
   SUPABASE      CORS CONFIG
  ┌──────────────┐  ┌────────────────────┐
  │ Connection   │  │ Allowed Origins:   │
  │ to Database  │  │ ✓ localhost:3000   │
  └──────────────┘  │ ✓ vercel.app       │
                    │ ✓ custom-domain.com│
                    └────────────────────┘


┌────────────────────────────────────────────────────┐
│  FRONTEND ENVIRONMENT VARIABLES (Vercel)           │
│  ──────────────────────────────────────────────── │
│  REACT_APP_API_URL = https://backend-xxx.vercel.app
│  (Note: REACT_APP_ prefix required for React)     │
└──────────────┬─────────────────────────────────────┘
               │ Used by frontend API calls
               │
               ▼
    ┌──────────────────────────┐
    │ axios.get(              │
    │   process.env.REACT_APP_│
    │   API_URL + '/api/...'  │
    │ )                        │
    └──────────────────────────┘
        │
        ▼
    Backend API
```

---

## Security & CORS Explanation

### What is CORS?
CORS (Cross-Origin Resource Sharing) is a browser security feature.

```
Without CORS Check:
┌─────────────────────────┐      ┌──────────────────┐
│ Frontend: evil.com      │      │ Backend: bank.com│
│                         │      │                  │
│ Can steal user's money! │────>│ ✗ BLOCKED        │
│                         │      │                  │
└─────────────────────────┘      └──────────────────┘


With CORS Check:
┌──────────────────────────────┐   ┌──────────────────┐
│ Frontend: yourapp.vercel.app │   │ Backend          │
│                              │   │ (has whitelist)  │
│ Server says: "Is yours okay?"│   │                  │
├──────────────────────────────┤   │ Whitelist:       │
│ Server checks:               │   │ ✓ yourapp.v...  │
│ "yourapp.vercel.app" in list?│──>│ ✓ localhost      │
│ YES! ✓                       │   │                  │
└──────────────────────────────┘   └──────────────────┘
        │
        ▼
    Request allowed!
```

### Your CORS Configuration
```javascript
// In backend/index.js

origin: function (origin, callback) {
  // Allow: no origin (Postman, curl)
  if (!origin) return callback(null, true);
  
  // Allow: localhost (development)
  if (origin.includes('localhost')) return callback(null, true);
  
  // Allow: all Vercel domains (production)
  if (origin.includes('vercel.app')) return callback(null, true);
  
  // Reject: anything else (security)
  callback(new Error('Not allowed by CORS'));
}
```

---

## Deployment Timeline

```
TIME  │ ACTION                              │ DURATION
──────┼─────────────────────────────────────┼──────────
00:00 │ Push to GitHub                      │ 1 sec
      │ git push origin main                │
──────┼─────────────────────────────────────┼──────────
00:10 │ Backend auto-deploys on Vercel      │ 2 min
      │ - Installs deps                     │
      │ - Builds                            │
      │ - Tests connection                  │
──────┼─────────────────────────────────────┼──────────
02:30 │ Frontend auto-deploys on Vercel     │ 3 min
      │ - Installs deps                     │
      │ - Builds React                      │
      │ - Optimizes                         │
──────┼─────────────────────────────────────┼──────────
05:30 │ ✓ Both apps live!                   │
      │ Test immediately                    │
──────┼─────────────────────────────────────┼──────────
06:00 │ Hard refresh browser                │ 10 sec
      │ Ctrl+Shift+R                        │
──────┼─────────────────────────────────────┼──────────
06:15 │ ✓ Ready for use!                    │

Total: ~6 minutes from push to production
```

---

## File Structure in Production

```
Vercel (Backend)
├── /api/auth
│   ├── POST /login      → Queries admin_accounts table
│   └── POST /logout     → Invalidates session
├── /api/policies
│   ├── GET /             → Fetch all policies
│   ├── POST /            → Create new policy
│   ├── PUT /:id          → Update policy
│   └── DELETE /:id       → Delete policy
└── /api/health
    └── GET /             → Returns {"status": "ok"}

Vercel (Frontend)
├── /                     → Login page
├── /records              → Dashboard
├── /static/
│   ├── js/main.*.js     → React app bundle
│   └── css/main.*.css   → Styles
└── /images/             → Images & assets

Supabase (Database)
└── Database: postgres
    ├── admin_accounts
    │   ├── admin_id (PK)
    │   ├── username
    │   ├── password
    │   └── created_at
    └── insurance_policies
        ├── id (PK)
        ├── coc_number
        ├── or_number
        ├── assured
        ├── plate_no
        ├── premium
        ├── is_deleted
        └── ... (other fields)
```

---

## What Happens During Deployment

```
PHASE 1: Preparation
├─ Vercel receives webhook from GitHub
├─ Downloads your code
├─ Creates build container
└─ Installs dependencies (npm install)

PHASE 2: Build
├─ Backend:
│  └─ Compiles/validates JavaScript
├─ Frontend:
│  ├─ Compiles React code
│  ├─ Optimizes CSS/JS
│  ├─ Creates build/ folder
│  └─ Minifies assets
└─ Both: Injects environment variables

PHASE 3: Deploy
├─ Uploads built files to Vercel CDN
├─ Assigns URL and SSL certificate
├─ Routes traffic through Vercel
└─ Caches assets globally

PHASE 4: Ready
├─ Your app is live
├─ Health check passes
└─ Users can access it
```

---

## Key Points to Remember

1. **Environment Variables are SECRET**
   - SUPABASE_KEY should never be in GitHub
   - Set them in Vercel Settings, not in code
   - Backend .env is local-only

2. **CORS is Critical**
   - Frontend domain must be in backend whitelist
   - Update backend/index.js when changing domains
   - Vercel domains have pattern: `*.vercel.app`

3. **Auto-Redeploy Works When:**
   - You push to GitHub
   - Backend and frontend are separate Vercel projects
   - Environment variables are set

4. **That's why:**
   - After updating CORS → Push code → Vercel redeploys
   - After updating env vars → Push code NOT needed
   - Just click "Redeploy" in Vercel dashboard

5. **Testing Locally:**
   - Always test locally first: `npm run dev` (backend), `npm start` (frontend)
   - Find issues before pushing to GitHub
   - Save time on redeployments

---

This architecture ensures:
✅ Security (HTTPS, CORS, credentials)
✅ Scalability (Vercel & Supabase auto-scale)
✅ Reliability (Multiple data centers)
✅ Performance (CDN caching, database optimization)
