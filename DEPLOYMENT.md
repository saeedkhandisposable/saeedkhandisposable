# SAEED KHAN DISPOSABLE PRODUCTS — Deployment Guide

This application is pre-configured for **Google Firebase Hosting**, **Firestore**, **Firebase Authentication**, and **Firebase Storage**.

## Provisioned Firebase Project
- **Project ID**: `optimal-set-04flp`
- **Firestore Database ID**: `ai-studio-965d7f47-59cc-452d-bca3-0e60565c6468`
- **Storage Bucket**: `optimal-set-04flp.firebasestorage.app`
- **Bootstrapped Admin Email**: `tajuniqueproducts@gmail.com`

## 1. Prerequisites
Install the Firebase CLI globally if not already installed:
```bash
npm install -g firebase-tools
```

## 2. Sign In & Select Project
```bash
firebase login
firebase use optimal-set-04flp
```

## 3. Enable Firebase Storage & Deploy Rules
1. Open the Firebase Console for project `optimal-set-04flp`.
2. Navigate to **Build → Storage** and click **Get started** if not initialized yet.
3. Deploy both Firestore and Storage rules:
```bash
firebase deploy --only firestore:rules,storage
```

## 4. Configure Authentication
- **Google Sign-In** is already configured for secure admin and customer login.
- Your authorized admin account is `tajuniqueproducts@gmail.com` (verified email).
- To add additional admins, sign in as `tajuniqueproducts@gmail.com` and add a document in Firestore under `/admins/{userUid}` containing `uid`, `email`, `displayName`, and `addedAt` (timestamp).
- If you also want **Email / Password** login, enable it manually under **Firebase Console → Build → Authentication → Sign-in method**.

## 5. Build & Deploy to Firebase Hosting
```bash
npm install
npm run build
firebase deploy --only hosting
```
Your production URL will be printed in the terminal (e.g. `https://optimal-set-04flp.web.app`).

## 6. First-Time Store Setup
1. Open your deployed site and navigate to **Admin**.
2. Sign in with `tajuniqueproducts@gmail.com`.
3. Click **Load Starter Catalog** to populate all 9 product categories and 14 starter products in Firestore.
4. Open **Store Settings** inside the Admin Dashboard to set your real Pakistani WhatsApp business number (format: `923XXXXXXXXX`), delivery fee (PKR), free delivery threshold, and shop address.

## 7. Security Note
Please review and harden `firestore.rules` and `storage.rules` before sharing broadly with the public. Test all role-based access rules using the Firebase Emulator Suite (`firebase emulators:start`) when making schema changes.
