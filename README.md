# Axiomora.ai Business Command Centre — Vercel Deployable Starter

## Deploy to Vercel

### Option 1: Deploy from GitHub (recommended)
1. Extract this ZIP.
2. Create a new GitHub repository and upload the extracted project files.
3. In Vercel, choose **Add New → Project** and import that repository.
4. Vercel should detect **Vite** automatically. Confirm these settings:
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`
5. Select **Deploy**.

### Option 2: Deploy with Vercel CLI
Install Node.js 20+ and run these commands from the extracted project folder:

```bash
npm install
npm run build
npx vercel
```

Follow the CLI prompts. For a production deployment, run:

```bash
npx vercel --prod
```

## Included
- Vite + React application
- Vercel configuration (`vercel.json`)
- SPA route rewrite
- Responsive Axiomora.ai dashboard UI
- Interactive charts and demo data
- Quick-add forms and local demo persistence

## Important
This ZIP is configured for Vercel deployment as a frontend prototype. It does **not** provision a production database, authentication, server-side APIs, or secure multi-device persistence. Demo records are stored in the browser's local storage and are not shared between users or devices. Connect Supabase/PostgreSQL and implement secure authentication before entering real business or financial data.

No Vercel account credentials or secrets are included or required for this frontend-only demo.
