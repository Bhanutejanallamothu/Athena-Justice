# Athena Justice — Law Enforcement & Justice Operations Platform

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![Security Audit](https://img.shields.io/badge/security-audited-blue.svg)]()
[![License](https://img.shields.io/badge/license-private-lightgrey.svg)]()

## Overview
Athena Justice is an enterprise web application designed for law enforcement, judicial case officers, and legal operational teams. Built with Next.js and Firebase, it provides a secure administrative dashboard, evidentiary audit logging, case review workflows, and case dossier tracking.

## Features
- **Case Dossier Management:** Creation, retrieval, and status tracking for legal investigations.
- **Role-Based Access Control:** Differentiated access levels for Officers, Investigators, and Supervisors.
- **Evidence Tracking:** Structured logging of physical and digital chain of custody records.
- **Interactive Metrics Dashboard:** Real-time metrics on open, pending, and resolved cases.

## Architecture
```mermaid
flowchart TD
    Officer["Officer / Investigator"] --> UI["Next.js App Router (Frontend)"]
    UI --> Actions["Next.js Server Actions"]
    Actions --> Auth["Firebase Authentication"]
    Actions --> Store["Firestore Evidentiary Store"]
```

## User Flow
```mermaid
sequenceDiagram
    autonumber
    actor Officer as Law Enforcement Officer
    participant UI as Next.js Justice Portal
    participant Auth as Firebase Auth
    participant Store as Firestore Case DB

    Officer->>UI: Login with departmental badge credentials
    UI->>Auth: Verify officer credentials & role
    Auth-->>UI: Session established (Role: Officer)
    Officer->>UI: Open "Register New Case Dossier"
    Officer->>UI: Enter incident details, suspects, and evidentiary notes
    UI->>Store: Write case record to 'cases' collection
    Store-->>UI: Case ID generated
    UI-->>Officer: Display case dossier with evidentiary tracking timeline
```

## Technology Stack
| Layer | Technology | Purpose |
|---|---|---|
| Framework | Next.js 15 (App Router) | Enterprise React application framework |
| Language | TypeScript | Type safety and domain contracts |
| UI Components | Tailwind CSS, Radix UI | Accessible design system and operational UI |
| Auth & DB | Firebase Auth & Firestore | Secure user authentication and NoSQL data storage |
| Cloud Services | Firebase App Hosting | Cloud runtime and hosting infrastructure |

## Infrastructure
- **Server Port:** 3000
- **Cloud Architecture:** Firebase Cloud Platform (Firestore, Authentication)

## Project Structure
```text
Athena-Justice/
├── src/
│   ├── app/             # App Router pages (cases, evidence, dashboard, login)
│   ├── components/      # UI primitives, CaseCard, EvidenceTimeline
│   ├── context/         # AuthContext and role permissions
│   ├── firebase/        # Firebase client initialization
│   └── lib/             # Utility helpers
├── apphosting.yaml      # Firebase App Hosting configuration
├── package.json         # Dependencies and scripts
├── .env.example         # Environment template
├── .gitignore           # Git ignore definitions
└── README.md            # Technical documentation
```

## Prerequisites
- Node.js >= 18.x
- npm >= 9.x
- Firebase Project with Firestore and Auth enabled

## Environment Variables
Copy `.env.example` to `.env.local` and configure placeholders:
```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key_here
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id_here
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_id_here
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id_here
```

## Local Development Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Bhanutejanallamothu/Athena-Justice.git
   cd Athena-Justice
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure environment variables:
   ```bash
   cp .env.example .env.local
   ```
4. Start development server:
   ```bash
   npm run dev
   ```
5. Navigate to `http://localhost:3000`.

## Docker Setup
*Not detected in repository. Standard Next.js standalone containerization supported.*

## Database Setup
Firestore collections used:
- `cases` - Case dossiers and case statuses.
- `evidence` - Evidence tracking items and custody logs.
- `audit_logs` - User access and modification records.

## API Documentation
- `GET /api/cases` - List all cases filtered by status and assigned officer.
- `POST /api/cases` - Create new legal case dossier.
- `PUT /api/cases/:id/status` - Transition case status (Open, Under Investigation, Closed).

## Deployment
Deploy to Firebase App Hosting or Vercel:
```bash
npm run build
```

## Security
- Role-based route middleware to restrict administrative panels.
- Data validation on legal case payloads using TypeScript schema constraints.
- Sensitive environment parameters kept out of client bundles.

## Testing
Run project linter:
```bash
npm run lint
```

## Troubleshooting
- **Firestore Permission Denied:** Update Firestore security rules in Firebase console to allow authenticated access.

## Future Improvements
- Digitally signed evidentiary PDF report exports.
- Automated court date scheduling and legal calendar synchronization.

## License
All rights reserved by repository owner.
