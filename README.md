# ML Dataset Marketplace

A full-stack marketplace for publishing, reviewing, purchasing, and downloading machine learning datasets.

This repository contains:

- A public user-facing React frontend
- A React admin dashboard for moderation and user management
- A Node.js + Express backend API with MongoDB, Cloudinary, GridFS, Stripe, and Gemini integration

## Project Overview

The platform enables dataset creators to upload dataset metadata and preview assets, while preserving dataset archives in GridFS. Admins review submissions and approve or reject them. Buyers can purchase approved datasets through Stripe and download assets after successful payment.

### Core Capabilities

- User registration and login with JWT authentication
- Dataset upload workflow with moderation status (`pending`, `approved`, `rejected`)
- Public browsing of approved datasets with pagination and category insights
- Admin review queue for dataset approval/rejection
- Stripe payment session creation and purchase tracking
- Dataset archive upload/download via MongoDB GridFS
- AI-assisted dataset matching endpoint using Google Gemini

## Repository Structure

```text
ML-Dataset-Marketplace/
├── frontend/   # Public user website (React + Vite)
├── admin/      # Admin dashboard (React + Vite)
└── backend/    # API server (Node.js + Express + MongoDB)
```

## Tech Stack

### Frontend (Public)

- React 19
- Vite
- React Router
- TanStack React Query
- Axios
- Tailwind CSS
- Stripe JS + React Stripe

### Admin

- React 19
- Vite
- React Router
- TanStack React Query
- Axios
- Recharts
- Tailwind CSS

### Backend

- Node.js + Express
- MongoDB + Mongoose
- JWT authentication
- Multer + Cloudinary (media assets)
- MongoDB GridFS (dataset archive storage)
- Stripe payments
- Google Gemini API integration

## Applications and Default URLs

Run each app in a separate terminal:

- Backend API: http://localhost:8000
- Frontend app: http://localhost:5173
- Admin app: http://localhost:5174 (or next available Vite port)

## Prerequisites

- Node.js 18+
- npm 9+
- MongoDB Atlas cluster (or local MongoDB)
- Cloudinary account
- Stripe account (test key for development)
- Gemini API key

## Environment Configuration

Create a file named `.env` inside `backend/`.

Use this template (replace placeholders with your own values):

```env
PORT=8000
MONGODB_URI=<your_mongodb_connection_string_without_db_name>
ACCESS_TOKEN_SECRET=<random_secure_string>
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=<random_secure_string>
REFRESH_TOKEN_EXPIRY=10d
ADMIN_EMAIL=<admin_login_email>
ADMIN_PASSWORD=<admin_login_password>
CLOUDINARY_CLOUD_NAME=<cloudinary_cloud_name>
CLOUDINARY_API_KEY=<cloudinary_api_key>
CLOUDINARY_API_SECRET=<cloudinary_api_secret>
GEMINI_API_KEY=<gemini_api_key>
STRIPE_SECRET_KEY=<stripe_secret_key>
NODE_ENV=development
```

Important notes:

- `MONGODB_URI` is used as a base URI; the backend appends `/ML-Dataset-MarketPlace` internally.
- Keep `.env` out of version control.
- If credentials were ever committed, rotate them immediately in provider dashboards.

## Installation

Install dependencies for each app:

```bash
cd backend
npm install

cd ../frontend
npm install

cd ../admin
npm install
```

## Running Locally

Start services in this order.

### 1) Start backend

```bash
cd backend
npm run dev
```

### 2) Start frontend

```bash
cd frontend
npm run dev
```

### 3) Start admin

```bash
cd admin
npm run dev
```

## Build Commands

Frontend build:

```bash
cd frontend
npm run build
```

Admin build:

```bash
cd admin
npm run build
```

Backend currently has a development script only. You can add a production start script in `backend/package.json` when preparing deployment.

## API Base and Main Route Groups

Base URL:

```text
http://localhost:8000/api/v1
```

Route groups:

- `/user` - registration, login, admin login, user stats/list
- `/dataset` - upload, moderation, browse, detail, categories, download
- `/purchase` - payment session, payment success handling, purchase status
- `/admin` - admin credential routes
- `/ai` - Gemini-powered recommendation/matching endpoint
- `/archive` - GridFS upload/download for ZIP archives

## Auth Notes

- Protected routes use JWT middleware.
- Token is expected in header:
  - `Authorization: Bearer <token>`
- Tokens are generated during user login/register and admin login flows.

## Data Workflow

1. User uploads dataset metadata + thumbnail + sample preview and references a GridFS archive ID.
2. Dataset is stored with `pending` status.
3. Admin reviews and marks as `approved` or `rejected`.
4. Only approved datasets appear in the public browse list.
5. Buyer checks out through Stripe.
6. On successful payment, purchase record and user purchase relation are updated.
7. Buyer can request download through backend download endpoints.

## Important Source Files

### Backend Entry and Config

- `backend/server.js`
- `backend/src/app.js`
- `backend/src/config/db.js`
- `backend/src/config/cloudinary.js`

### Backend Routes

- `backend/src/routes/user.route.js`
- `backend/src/routes/dataset.route.js`
- `backend/src/routes/purchase.route.js`
- `backend/src/routes/admin.route.js`
- `backend/src/routes/aiRoutes.js`
- `backend/src/routes/mongodb.route.js`

### Frontend Entry

- `frontend/src/App.jsx`
- `frontend/src/api/axios.js`

### Admin Entry

- `admin/src/App.jsx`
- `admin/src/api/axios.js`

## Current Gaps / Suggested Improvements

- Add root-level scripts to run all services together (for example, with `concurrently`).
- Add automated tests (unit + API integration + e2e).
- Add request validation middleware for stricter input checking.
- Add centralized error handling and structured logging.
- Add role-based authorization guard for admin-only routes.
- Add Docker and deployment manifests.
- Expand API documentation (OpenAPI/Swagger).

## Troubleshooting

### Backend fails to start

- Verify `backend/.env` exists and contains all required keys.
- Confirm MongoDB URI is valid and network access is enabled.
- Check if port 8000 is already used.

### Upload issues

- Confirm Cloudinary credentials are valid.
- Ensure request form field names match backend expectations (`thumbnail`, `samplePreview`, `originalFileId`).

### Payment issues

- Confirm Stripe secret key is valid.
- Ensure frontend origin matches Stripe success/cancel URL usage.

### Unauthorized API calls

- Ensure JWT token is sent in `Authorization` header.
- Confirm token secret values are consistent and not changed mid-session.

## Security Checklist

- Never commit real secrets to git.
- Rotate all API keys if they were exposed.
- Use different keys and databases for development and production.
- Enforce HTTPS in production.
- Consider adding rate limiting and CORS restrictions in production.

## License

No license file is currently defined in this repository. Add a LICENSE file if you intend to distribute this project publicly.
