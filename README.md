# CompliQ

**AI-assisted inspection and compliance dashboard for wind-turbine assets, built at Reude Technologies.**

🔗 **Live demo:** [compli-q.vercel.app](https://compli-q.vercel.app)

CompliQ brings blade-inspection results, asset analytics and inspection reports into one web dashboard, so engineers can review turbine condition and keep compliance records in a single place.

## Features

- **Turbine review dashboard:** review detected blade defects for each asset
- **Interactive 3D turbine** on the asset detail page
- **Analytics and reports**, including downloadable inspection-report PDFs
- **Solar asset dashboard** alongside wind
- **Accounts and admin views** with sign-in

## Tech stack

HTML · CSS · JavaScript · Node.js / Express (`backend/`) · Vercel

## Project layout

```text
CompliQ/
├── public/        Deployed frontend (images, 3D models, reports)
├── backend/       Express API
├── models/        3D turbine models
├── images/        Branding and UI images
├── index.html     Landing page
├── dashboard.html Main dashboard
└── vercel.json    Vercel deployment config
```

## Run locally

```bash
git clone https://github.com/Sanjai1312/CompliQ.git
cd CompliQ
npm install --prefix backend
npm --prefix backend start
```

To view only the frontend, open `index.html` with a static server such as VS Code Live Server.

## Related

An updated version of this project lives in [CompliQ_Mod](https://github.com/Sanjai1312/CompliQ_Mod).
