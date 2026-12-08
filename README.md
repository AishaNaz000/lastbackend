# SAHULAT — Everyday, Elevated

A premium dark-theme MERN service-booking platform. Frontend and backend remain separate deployable apps.

## Stack
- React + Vite + React Router
- Express + Node.js REST API
- MongoDB Atlas + Mongoose
- JWT authentication with customer/provider/admin roles
- Service catalogue, booking lifecycle, tracking, wallet simulation and notifications
- Responsive dark UI, animated hero, photo-led service cards and mobile navigation

## Run locally
1. Open a terminal in the `Sahulat_OneApp_MERN` folder.
2. Backend: `cd backend`, then `npm install`, then `npm run seed`, then `npm run dev`.
3. Open a second terminal in the project folder. Frontend: `cd frontend`, then `npm install`, then `npm run dev`.
4. Open `http://localhost:5173`.

**Important:** Your existing `backend/.env` and `frontend/.env` are preserved in this updated package. Do not replace the MongoDB Atlas connection string. Keep `.env` files private and do not upload them to GitHub.

## Demo accounts
Run `npm run seed` from `backend` to create the demo accounts and populate the expanded service catalogue. Demo password: `Sahulat@123`.
- customer: `customer@sahulat.pk`
- provider: `provider@sahulat.pk`
- admin: `admin@sahulat.pk`

Set your admin invite code in the existing backend `.env` before registering a new admin account.

## Booking and catalogue
The seed script adds 24 service types across home services, health, tutoring, auto, beauty, tech support, moving, events, daily essentials, care and fitness. Existing services are not deleted. The service catalogue is still loaded from MongoDB after the API responds; seed once to populate the new items.

## Deployment
Deploy `backend` and `frontend` as separate Vercel projects, with each folder as its Root Directory. Set `VITE_API_URL` in the frontend deployment to your deployed backend URL plus `/api`. Configure backend environment variables in Vercel using the same values from your private local `.env`. MongoDB Atlas Network Access must allow the deployed backend to connect.

## Honest functionality notes
- Booking status updates are refreshed by dashboard polling; Socket.IO is not included in this version.
- Wallet top-ups are simulated, not a live payment gateway.
- Document uploads use local disk in development. For persistent production uploads, configure Cloudinary or another object store.
- Service card photography loads from Unsplash and requires an internet connection.
- This package preserves the existing API routes, MongoDB connection module, and environment files. Always keep a backup of your `.env` before making deployment changes.


## Role-specific premium workspaces (Hackathon upgrade)
Each authenticated role now receives a distinct dashboard identity and tools:

### Admin — Sahulat Control
- Marketplace command-centre overview, booking lifecycle metrics and revenue summary.
- Provider trust desk with approve/reject actions.
- Customer directory and platform-wide booking search/filter.
- Service catalogue studio to create, edit, pause and re-publish services.
- Service/area insights and authenticated CSV export.

### Provider — Sahulat Pro
- Separate provider studio visual theme.
- Verified-provider request queue and assigned job pipeline.
- Job status workflow (accept, on the way, start, complete).
- Completed job value and job history ledger (not a payout statement).
- Verification profile with document/portfolio links submission.

### Customer — Sahulat Member Space
- Personal bookings, booking filters and cancellation for eligible requests.
- Wallet balance and demo top-up.
- Pay completed bookings from the simulated wallet.
- Save/favourite services and revisit them from the dashboard.
- Personal notification centre.

The three workspaces use different colour systems, banners, navigation, cards and responsive layouts. The existing API base URL, MongoDB connection module and `.env` files were not edited. The admin-only `/api/admin/users` and `/api/services/admin/all` endpoints support the new admin screens.

## Validation
- JSX/JavaScript syntax parsed successfully.
- CSS parsed successfully.
- Backend admin and services route syntax checked.
- A full Vite production build could not complete in this Linux environment because the supplied archive contains Windows-only Rollup optional binaries; install dependencies on the target machine with `npm install` and run `npm run build` from `frontend`.
