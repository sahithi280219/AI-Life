# GlobalReach Export Dashboard

Premium full-stack B2B export outreach platform for **Tibetan Singing Bowls**.
Manage international buyers, send Gmail outreach campaigns, share catalogs,
and track pipeline analytics — all from one modern SaaS-style dashboard.

## Tech Stack

**Frontend** — Vanilla HTML, CSS, JavaScript (no framework, fully responsive,
glassmorphism dark UI with smooth animations).

**Backend** — Node.js, Express.js, MongoDB (Mongoose), JWT auth, Nodemailer
(Gmail), Multer file uploads, Morgan logging.

## Project Structure

```
.
├── backend/
│   ├── config/          # DB + mailer
│   ├── controllers/     # auth, buyers, outreach, uploads, analytics
│   ├── middleware/      # auth, error, multer upload
│   ├── models/          # User, Buyer, Presentation, Outreach
│   ├── routes/          # REST endpoints
│   ├── uploads/         # uploaded catalogs (runtime)
│   ├── server.js
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── index.html
    ├── css/styles.css
    └── js/              # api, auth, buyers, outreach, uploads, analytics, app
```

## Getting Started

### 1. Backend

```bash
cd backend
cp .env.example .env       # fill in MONGO_URI, JWT_SECRET, Gmail credentials
npm install
npm run dev                # starts on http://localhost:5000
```

**Gmail setup:** Enable 2FA on your Gmail account, then create an
[App Password](https://myaccount.google.com/apppasswords) and paste it into
`GMAIL_APP_PASSWORD` in `.env`.

### 2. Frontend

Open `frontend/index.html` directly, or serve it:

```bash
cd frontend
npx serve .                # any static server works
```

The frontend talks to `http://localhost:5000/api` by default. To change it,
set `window.API_BASE` before `js/api.js` loads, or edit `frontend/js/api.js`.

Make sure `CLIENT_ORIGIN` in `backend/.env` matches your frontend URL
(e.g. `http://localhost:3000`).

## API Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | `/api/auth/register`         | Create account |
| POST   | `/api/auth/login`            | Sign in, returns JWT |
| GET    | `/api/auth/me`               | Current user |
| GET    | `/api/buyers`                | List buyers (filters: q, status, country, category) |
| POST   | `/api/buyers`                | Create buyer |
| PUT    | `/api/buyers/:id`            | Update buyer |
| DELETE | `/api/buyers/:id`            | Delete buyer |
| POST   | `/api/uploads/presentation`  | Upload catalog (multipart `file`) |
| GET    | `/api/uploads/presentations` | List catalogs |
| DELETE | `/api/uploads/presentations/:id` | Delete catalog |
| POST   | `/api/outreach/send`         | Send Gmail outreach to buyers + recipients |
| GET    | `/api/outreach`              | Outreach history |
| GET    | `/api/analytics/overview`    | Dashboard counters |

All routes except `/auth/*` require `Authorization: Bearer <jwt>`.

## Features

- 🔐 JWT auth (register / login / logout)
- 👥 Buyer CRUD with search, status, category, country
- ✉️ Gmail outreach with attached catalogs (Nodemailer)
- 📁 Drag & drop presentation/catalog uploads (Multer, 25MB)
- 📊 Analytics: buyers, emails sent/failed, deals won, top country
- 🎨 Premium dark UI with glassmorphism navbar, animated hero, hover effects
- 📱 Fully responsive (desktop, tablet, mobile)

## License

MIT
