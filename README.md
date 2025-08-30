# Gym Management System (Firebase)

A modular web app for gym admins and members.

## Features
- Firebase Auth with role-based routing (admin/member/user)
- Admin: CRUD members, manage packages, create/mark bills, monthly notifications, diet & supplements, CSV export
- Member: view bills & printable receipts, notifications, diet & supplements
- User: basic search
- Firestore action logging for every critical action

## Setup
1. Create a Firebase project → enable **Authentication (Email/Password)** and **Cloud Firestore**.
2. Copy your config into `scripts/firebase-config.js`.
3. Deploy via any static host (Firebase Hosting, GitHub Pages, Vercel) or open `index.html` locally.
4. Create your first admin document in `users/{uid}` with `role: 'admin'`.

## Data Model
users, members, packages, bills, notifications, dietPlans, supplements, logs

## Security
Use the included security rules in the project docs. Harden for production.

## Roadmap
- Cloud Functions for scheduled notices + FCM/email
- Payment gateway integration
- Server-side validation & stricter rules
- Pagination & indexes for larger datasets
