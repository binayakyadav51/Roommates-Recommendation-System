# Roommate Recommendation System

Production-ready MERN stack app with secure auth, preference-based matching,
favorites, connection requests, and Stripe one-time payments.

## Quick Start
1. Create backend env file:
   - Copy `backend/.env.example` to `backend/.env`
2. Install dependencies:
   - `npm install --prefix backend`
   - `npm install --prefix frontend`
3. Seed demo data:
   - `npm --prefix backend run seed`
4. Run servers:
   - `npm run server`
   - `npm run client`

Frontend: `http://localhost:5173`

## Demo Accounts
- Admin: `admin@roommatematch.app` / `demo1234`
- Users: `aarav@campus.edu`, `riya@campus.edu`, `meera@campus.edu` / `demo1234`

## Key Features
- JWT auth + email OTP verification
- Profile & preference builder
- Match explainability and scoring
- Favorites and connection requests
- The system provides complete user management including listing, verification, role control, activity tracking, and moderation to ensure security and scalability.
- Stripe Checkout one-time payments
- Admin dashboard for users/matches/payments

## Stripe Webhooks (Local)
Point Stripe webhook to:
`http://localhost:5000/api/payments/webhook`

Set `STRIPE_WEBHOOK_SECRET` in `backend/.env`.

## Deployment (Vercel + Render)
- Frontend (Vercel): build `frontend`, set `VITE_API_URL` if needed
- Backend (Render): set all env vars from `backend/.env.example`

## Notes
- Email OTP uses SMTP. If SMTP is not configured in dev, the OTP code is returned
  in the signup response for testing.
