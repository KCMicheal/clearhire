# ClearHire

ClearHire is a lightweight criminal record validation platform built to help validate Torre users’ eligibility for hiring by cross-checking public criminal records.

This document is the **single source of truth** for architecture, structure, and system flow.

---

## 🎯 Goal

- Verify whether a provided name belongs to a Torre user
- Cross-check the user against public criminal record data
- Return a clear eligibility signal
- Allow reporting flagged profiles to Torre via email

---

## 🧠 High-Level Architecture

Frontend (React)
→ Backend API (Node + Express)
→ Torre API (User verification)
→ Criminal Records API (Background check)
→ Email Service (Reporting)

---

## Frontend

React

TypeScript

Vite

Tailwind CSS (fast UI, easy loading states)

## Backend

Node.js

TypeScript

Express.js

Axios (API calls)

Zod (input validation)

## Infra / Utilities

Nodemailer (email reports to Torre)

Email validation API (e.g. ZeroBounce / Abstract)

dotenv (secrets)

Basic rate limiting (express-rate-limit)


## 🧩 System Flow

1. User enters a **full name** on the landing page
2. Frontend sends request to backend `/scan`
3. Backend:
   - Validates input
   - Queries Torre API to confirm user existence
   - If not found → return `NOT_TORRE_USER`
4. If Torre user exists:
   - Query Complete Criminal Checks API
   - Normalize and score results
5. Backend returns:
   - User info
   - Torre profile link
   - Scan status:
     - `CLEAR`
     - `FLAGGED`
     - `INCONCLUSIVE`
6. If `FLAGGED`:
   - Frontend exposes **Report to Torre** action
   - Email sent to Torre support with evidence

---

## 🖥️ Frontend Structure

/src
├── pages
│ ├── Landing.tsx
│ ├── ScanResult.tsx
├── components
│ ├── SearchInput.tsx
│ ├── Loader.tsx
│ ├── ResultCard.tsx
├── services
│ ├── api.ts
├── types
│ ├── ScanResult.ts

---

## 🧠 Backend Structure

/src
├── routes
│ ├── scan.ts
├── services
│ ├── torre.service.ts
│ ├── criminalCheck.service.ts
│ ├── email.service.ts
├── validators
│ ├── scan.schema.ts
├── utils
│ ├── scoreNormalizer.ts
├── index.ts

---

## 🔗 External APIs

### Torre API
- Endpoint: `POST https://torre.ai/api/entities/_searchStream`
- Request_Body: `  {
                                    "query": "Renan Peixoto",
                                    "identityType": "person",
                                    "limit": 10,
                                    "meta": true,
                                    "excludeContacts": true
                                }` 
- Purpose: Validate if name exists as a Torre person
- Returns metadata and profile slug

### Criminal Check API
- Endpoint:
https://completecriminalchecks.com/api/search.php
- Docs: https://completecriminalchecks.com/members/docs.php
- Used for public criminal record search
- Results normalized into:
  - Records count
  - Severity
  - Match confidence

---

## 🚨 Result States

| State | Meaning |
|-----|-------|
| NOT_TORRE_USER | Name not found on Torre |
| CLEAR | No criminal records found |
| FLAGGED | Records found |
| INCONCLUSIVE | Partial or ambiguous data |

---

## 📧 Reporting Flow

- Triggered only when result = `FLAGGED`
- Email includes:
  - Name searched
  - Torre profile link
  - Criminal record summary
  - Timestamp

---

## 🔐 Security Notes

- API keys stored in `.env`
- Rate-limited scan endpoint
- No criminal data persisted
- Logs anonymized

---

## 🧪 Future Extensions

- Authenticated recruiter accounts
- Scan history (hashed names)
- Confidence scoring model
- Torre webhook integration (if available)

## 🚀 How to Run the Project

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or newer recommended)
- [npm](https://www.npmjs.com/) (comes with Node.js)

### 1. Clone the Repository

```sh
git clone https://github.com/KCMicheal/clearhire.git
cd clearhire
```

### 2. Install Dependencies

#### Frontend

```sh
cd frontend
npm install
```

#### Backend

```sh
cd ../backend
npm install
```

### 3. Configure Environment Variables

- Copy `.env.example` to `.env` in both `frontend` and `backend` folders and fill in the required values.

### 4. Run the Applications

#### Start the Backend

```sh
cd backend
npm run dev
```

#### Start the Frontend

Open a new terminal window/tab, then:

```sh
cd frontend
npm run dev
```

- The frontend will typically be available at [http://localhost:5173](http://localhost:5173)
- The backend will typically be available at [http://localhost:3000](http://localhost:3000)

---

## 🛠️ Troubleshooting Tailwind & PostCSS

- Make sure `tailwindcss` and `postcss` are installed in the `frontend` directory.
- If you encounter PostCSS or Tailwind errors, try deleting `node_modules` and `package-lock.json`, then reinstall dependencies:

```sh
rm -rf node_modules package-lock.json
npm install
```

---