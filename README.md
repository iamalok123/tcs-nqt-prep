# TCS NQT Prep — Master Syllabus & 6-Week Planner

An interactive TCS NQT preparation dashboard and 6-week (42-day) study planner covering all 62 Quant, Logical, and Verbal topics, with optional Google Sign-In and real-time cross-device sync via Firebase.

## Features
- **Executive Coverage Dashboard** with live KPIs and Chart.js visualizations
- **6-Week (42-Day) Interactive Study Guide** with synchronized checkboxes
- **62-Topic Master Syllabus Tracker** with search, filtering, and expandable guidance
- **Exam-Day Nuances & PYQ Formula Vault**
- **Cross-Device Sync (Firebase Auth + Cloud Firestore)** with automatic `localStorage` fallback

## Environment Variables
Create a `.env` file in the root directory (ignored by git):

```env
FIREBASE_API_KEY=your_api_key
FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_project_id.firebasestorage.app
FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
FIREBASE_APP_ID=your_app_id
FIREBASE_MEASUREMENT_ID=your_measurement_id
```

Then run:
```bash
npm run build
```
This generates `env-config.js` from `.env` (or from environment variables on Vercel).

## Deployment (Vercel)
1. Import this repository into [Vercel](https://vercel.com).
2. Add the 7 `FIREBASE_*` variables under **Project Settings → Environment Variables**.
3. Deploy — Vercel will automatically run `npm run build` to generate `env-config.js`.
4. Add your Vercel domain under **Firebase Console → Authentication → Settings → Authorized domains**.
