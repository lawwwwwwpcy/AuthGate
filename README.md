# AuthGate (React + Vite frontend)

Google login frontend for the Activity 5 backend.

## Run on your PC

1. Install Node.js 18+.
2. In this folder, check that `.env` exists with this single line (plain text, no brackets):

   VITE_API_URL=https://activity-5-it109.onrender.com

3. Run:

   npm install
   npm run dev

4. Open http://localhost:5173 (the port must be 5173) and click "Login with Google".

The backend (Render) must have CORS_ORIGIN=http://localhost:5173 and AUTH_SUCCESS_REDIRECT_URL=http://localhost:5173/home.
The free Render server sleeps when idle: open https://activity-5-it109.onrender.com/api/health first and wait up to a minute.

## Deploying to Vercel

Add the environment variable VITE_API_URL (plain URL) in Vercel > Settings > Environment Variables, then redeploy.
