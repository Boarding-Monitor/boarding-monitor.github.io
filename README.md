# Boarding Monitor

Gate and boarding control companion for MSFS 2024 (Fenix A320 + GSX). Live at https://boarding-monitor.github.io

- `index.html` – the app (login via Firebase Authentication, data in Firestore, one private space per user)
- `firebase-config.js` – Firebase web app config (not secret)
- `firestore.rules` – Firestore security rules (copy into Firebase console → Firestore → Rules)
