# MORV — Finance & Productivity Workspace

A bilingual finance and productivity workspace built with React, TypeScript, Firebase, and Express. The application brings personal or small-business finance tools and everyday workspace features into one interface.

## Overview

MORV combines a finance dashboard with task and file workflows. The interface supports Arabic and English and is designed around an Egyptian-pound (EGP) financial context.

## Core modules

- **Finance:** transactions, budgets, savings goals, debts, subscriptions, and invoices
- **Productivity:** tasks and habit tracking
- **Workspace:** file records and user profile settings
- **AI assistant:** an in-app assistant interface and chat history
- **Receipts:** receipt-scan records and related finance workflows
- **Notifications:** notification list and read/unread actions
- **Analytics:** finance history and dashboard visualizations
- **Authentication:** email/password and Google sign-in through Firebase Authentication

## Technology

- React 19 + TypeScript
- Vite
- Firebase Authentication
- Cloud Firestore
- Express
- Tailwind CSS 4
- Recharts
- Motion
- Lucide React

## Architecture

The frontend is organized around reusable components and a Firebase context provider. Authentication state and application records are integrated with Firebase services; the Express entry point provides the server runtime.

```text
src/
├── components/   Finance, productivity, workspace, and assistant UI
├── context/      Firebase-backed application state
├── types.ts      Domain models
├── firebase.ts   Firebase initialization and error handling
└── App.tsx       Main application and workspace navigation

server.ts         Express server entry point
firestore.rules   Firestore access-control rules
```

## Run locally

**Requirements:** Node.js, npm, and a Firebase project configured for the application.

```bash
git clone https://github.com/omar-adryano/MORV-APP.git
cd MORV-APP
npm install
npm run dev
```

The development command starts the TypeScript Express server. Configure and verify the Firebase project settings and authentication providers before using the application with real accounts or data.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the frontend and bundle the server |
| `npm start` | Run the built server |
| `npm run lint` | Run the TypeScript check |

## Security and deployment

- Review Firestore rules against every data operation before deployment.
- Keep server-side credentials and private API keys out of the repository.
- Restrict production origins and verify server-side authorization.
- Test authentication, data isolation, and all finance workflows using non-production accounts before launch.

## Project status

The repository contains the application UI, Firebase integration, Firestore rules, and Express server entry point. Production readiness, external service configuration, and end-to-end behavior should be validated in the target environment.

## License

No license is currently specified. All rights reserved unless a license is added to this repository.
