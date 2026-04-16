# Full-Stack Integration Steps

This document outlines the exact procedure required to connect the React Vite frontend to the Golang Backend and ensure smooth communication without CORS errors.

## 1. Refresh the Frontend Codebase
Before starting, ensure you have the absolute latest frontend code by completely removing any old copies and recloning it from GitHub.
```bash
rm -rf CFit
git clone https://github.com/mehdiblk311/CFit.git
```

## 2. Unified the Monorepo (`cp`)
Instead of having backend and frontend floating in separate directories, copy the Go code directly inside the `CFit/Backend/` folder.
* **Why:** This allows you to manage both the UI code and Database/API architecture side-by-side in one workspace.

**The Fix:**
Run the following command:
```bash
mkdir -p CFit/Backend
cp -a gorm-goLang/* CFit/Backend/
```

## 3. Configure the Vite Proxy (`vite.config.js`)
Insert a proxy rule that tells the Vite development server to intercept any request heading to `/v1` and forward it to the Go backend on `localhost:8080`.
* **Why:** This acts as a network bridge and prevents CORS (Cross-Origin Resource Sharing) browser errors that block React from talking directly to Go.

**The Fix:**
Change `/api` to `/v1` (or add the block if missing) inside `vite.config.js`:
```javascript
proxy: {
  '/v1': {
    target: 'http://localhost:8080',
    changeOrigin: true,
    secure: false,
  }
}
```

## 4. Remove Direct URL Bypasses (`src/api/client.js`)
Inside the central API configuration, the URL must be cleared so Axios sends requests to the proxy rather than directly linking to the backend.
* **Why:** Specifying `localhost:8080` in the frontend code bypasses the Vite proxy completely. Making it empty forces Axios to ping its own port (`5173`), letting the proxy safely route it.

**The Fix:**
Change the API base URL to an empty string:
```javascript
const API_BASE_URL = '';
```

## 5. Ensure Hidden Config Files exist (`.env`)
When a repository is recloned via `git`, hidden `.env` files are ignored and left behind. 
* **Why:** Docker compose will fail to build if required `.env` files are missing.

**The Fix:**
Recreate empty tracking files where necessary:
```bash
touch Backend/exercises_lib_service/.env
```

## 6. Verify the Connection
Boot up both servers:
1. `cd Backend && make run`
2. `npm run dev`

Navigate to `http://localhost:5173/signup` and test the duplicate email rejection rule. If you see a `duplicate key value violates unique constraint` in the backend logs, the integration is perfectly whole.
