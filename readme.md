
```markdown:Vercel Deployment & Permanent Media Guide:VERCEL_DEPLOY.md
# Deploying `devmahato.` Portfolio to Vercel (With Live Admin Uploads & Client Inbox)

Your `index.html` is a standalone, zero-dependency site with built-in **Visitor Read-Only Mode** and **Studio Admin Mode (`PIN: 2026`)**.

---

## 1. Enable Permanent Cloud Uploads & Contact Inbox on Vercel (2 Minutes)

So that photos/videos you post as Admin—and messages visitors submit on your Contact page—persist permanently on your live Vercel URL:

1. Go to [**console.firebase.google.com**](https://console.firebase.google.com) (free Spark plan) and click **Create a project**.
2. Enable **Authentication → Sign-in method → Anonymous** (`Enable` + `Save`).
3. Enable **Firestore Database → Create database** (choose `asia-south1` Mumbai for fast India latency).
4. In **Project Settings (gear icon) → Your apps → Web (`</>`)**, copy your `firebaseConfig` object and paste it into `VERCEL_FIREBASE_CONFIG` inside `index.html`:

```js
const VERCEL_FIREBASE_CONFIG = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

*(Optional: you can also change `const STUDIO_ADMIN_PIN = '2026';` in `index.html` to your own private PIN before deploying.)*

---

## 2. How Visitor vs. Admin Works Live on Vercel

- **Regular Visitors:** See a clean, read-only gallery across all 7 categories, Before/After comparison sliders, the Full-Screen viewer, and the Contact form. No upload buttons or admin inbox are visible.
- **You (Admin):** Click **`🔒 ADMIN`** in the top-right header (or press `Alt + Shift + A`) and enter your PIN (`2026`). You can then:
  1. Upload images or paste video/image URLs inside any **Work** category (`#work/typography`, `#work/colour-grading`, etc.) and delete items anytime.
  2. Read every message visitors submit on the **Contact** page inside **Received Visitor Inquiries**.

---

## 3. Deploy to Vercel

1. Create a folder (`devmahato-portfolio/`) containing `index.html` and `vercel.json`.
2. Push to **GitHub** and import at [**vercel.com**](https://vercel.com) (keep Framework Preset as `Other`), **or** run `npx vercel --prod` from your folder.
```

I have updated `index.html` and `VERCEL_DEPLOY.md` so everything works seamlessly **after deploying to Vercel**:
- **Ready-to-Connect `VERCEL_FIREBASE_CONFIG`:** Paste your free Firebase Web App keys into `VERCEL_FIREBASE_CONFIG` in `index.html` before pushing to Vercel so your Admin work uploads and visitor contact messages persist permanently on your live site.
- **Restored All 7 Visual Categories & Lightbox Controls:** Restored the complete `VISUAL_CATEGORIES` array and lightbox/full-screen button handlers so every category gallery, Before/After slider, and `⛶ FULL` viewer works cleanly both in preview and on Vercel.