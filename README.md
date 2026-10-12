<div align="center">
  <img src="assets/banner.svg" alt="LedgerTurf banner" width="100%">

  <p><code>Turf booking platform for Dhaka with three role-based dashboards for players, owners and admins</code></p>

  <p>
    <a href="https://ledgerturf.vercel.app/login"><img src="https://img.shields.io/badge/TRY_IT_LIVE-LOG_IN_NOW-34d399?style=for-the-badge&logo=vercel&logoColor=0B0E1A&labelColor=0B0E1A" alt="Try it live, log in now"></a>
    <a href="https://github.com/Saji-d/ledgerturf"><img src="https://img.shields.io/badge/SOURCE-Saji--d%2Fledgerturf-8b7cf6?style=for-the-badge&logo=github&logoColor=8b7cf6&labelColor=0B0E1A" alt="Source code"></a>
    <img src="https://img.shields.io/badge/STATUS-LIVE-34d399?style=for-the-badge&labelColor=0B0E1A" alt="Status live">
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-0B0E1A?style=flat-square&logo=react&logoColor=8b7cf6" alt="React">
    <img src="https://img.shields.io/badge/Vite-0B0E1A?style=flat-square&logo=vite&logoColor=8b7cf6" alt="Vite">
    <img src="https://img.shields.io/badge/Redux_Toolkit-0B0E1A?style=flat-square&logo=redux&logoColor=8b7cf6" alt="Redux Toolkit">
    <img src="https://img.shields.io/badge/Tailwind-0B0E1A?style=flat-square&logo=tailwindcss&logoColor=8b7cf6" alt="Tailwind">
    <img src="https://img.shields.io/badge/Node.js-0B0E1A?style=flat-square&logo=nodedotjs&logoColor=8b7cf6" alt="Node.js">
    <img src="https://img.shields.io/badge/Express-0B0E1A?style=flat-square&logo=express&logoColor=8b7cf6" alt="Express">
    <img src="https://img.shields.io/badge/MongoDB-0B0E1A?style=flat-square&logo=mongodb&logoColor=8b7cf6" alt="MongoDB">
    <img src="https://img.shields.io/badge/Vercel-0B0E1A?style=flat-square&logo=vercel&logoColor=8b7cf6" alt="Vercel">
  </p>

  <p>
    <a href="#-overview">Overview</a> · <a href="#-try-it-live">Try it live</a> · <a href="#-highlights">Highlights</a> · <a href="#-roles">Roles</a> · <a href="#-preview">Preview</a> · <a href="#-architecture">Architecture</a> · <a href="#-tech-stack">Tech Stack</a> · <a href="#-getting-started">Getting Started</a> · <a href="#-roadmap">Roadmap</a>
  </p>
</div>

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Overview

LedgerTurf is a MERN stack application for the sports community in Dhaka, Bangladesh. It connects turf owners with players through slot-based booking, owner dashboards and an admin approval queue, all behind role-based access control.

- **Who it is for:** players who want to find and book a pitch, owners who run facilities and admins who moderate the platform.
- **Why it exists:** booking a turf in Dhaka usually means phone calls and guesswork. LedgerTurf puts availability, pricing and approval in one place.
- **Honest scope:** a full-stack portfolio project deployed on Vercel with seeded demo data. The geo radius search is implemented but disabled in the deployed build (see [Architecture](#-architecture)).

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Try it live

<div align="center">
  <a href="https://ledgerturf.vercel.app/login"><img src="https://img.shields.io/badge/OPEN_THE_LOGIN_PAGE-ledgerturf.vercel.app%2Flogin-34d399?style=for-the-badge&logo=vercel&logoColor=0B0E1A&labelColor=0B0E1A" alt="Open the login page"></a>
</div>

<br>

Pick a role card below and sign in. Every role has a different dashboard, so try all three.

| Role | Email | Password | Lands on after login | What this role can do |
| :--- | :--- | :--- | :--- | :--- |
| **Player** | `player@gmail.com` | `password123` | `/dashboard/player` | Browse and filter turfs, book slots, review bookings |
| **Turf owner** | `owner1@gmail.com` | `password123` | `/dashboard/owner/turfs` | Manage listings, see reservations and revenue analytics, create listings |
| **Super admin** | `admin@ledgerturf.com` | `password123` | `/dashboard/admin/approvals` | Approve listings, manage players and owners, view platform stats |

Two more owner accounts, `owner2@gmail.com` and `owner3@gmail.com`, use the same password if you want to see another owner's listings.

<table>
<tr>
<td width="33%" valign="top">

**Try first as a Player**

1. Open `/turfs` and filter by area, sport or hourly rate.
2. Open a turf and pick a date to see unavailable slots.
3. Book a slot, then check `/dashboard/player` for it.

</td>
<td width="33%" valign="top">

**Try first as an Owner**

1. Start on `/dashboard/owner/turfs` for your listings.
2. Open `/dashboard/owner/reservations` for incoming bookings.
3. Check `/dashboard/owner/analytics` and `/dashboard/owner/new-listing`.

</td>
<td width="33%" valign="top">

**Try first as an Admin**

1. Review the queue at `/dashboard/admin/approvals`.
2. Browse `/dashboard/admin/players` and `/dashboard/admin/owners`.
3. See platform numbers at `/dashboard/admin/stats`.

</td>
</tr>
</table>

> These are shared demo accounts for everyone who visits, so data may be reset and other visitors may have changed things. Please be kind and do not store anything personal.

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Highlights

<table>
<tr>
<td width="33%" valign="top"><b>Time-zone-correct booking</b><br>Availability is calculated on the backend in UTC+6 so slots match Dhaka time everywhere.</td>
<td width="33%" valign="top"><b>Smart discovery</b><br>Filter turfs by neighbourhood, sport and hourly rate, with a dedicated Night Owl page for late slots.</td>
<td width="33%" valign="top"><b>Three real dashboards</b><br>Separate player, owner and admin experiences with route-level role checks.</td>
</tr>
<tr>
<td valign="top"><b>Owner analytics</b><br>Revenue and performance views based on reservations.</td>
<td valign="top"><b>Admin approval queue</b><br>New listings stay hidden until a super admin approves them.</td>
<td valign="top"><b>Maps and uploads</b><br>Google Maps for location and Cloudinary-backed image uploads for listings.</td>
</tr>
</table>

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Roles

| Role | Experience |
| :--- | :--- |
| **Player** | Discover turfs, view details and reviews, book and cancel slots from a personal dashboard. |
| **Turf owner** | Create listings with images and a map pin, track reservations and view revenue analytics across owned venues. |
| **Super admin** | Approve listings, manage player and owner accounts and watch platform-wide stats. |

<details>
<summary><b>Dashboard routes</b></summary>

| Area | Routes |
| :--- | :--- |
| Public | `/`, `/login`, `/register/player`, `/register/owner`, `/turfs`, `/turfs/night`, `/turfs/:id` |
| Player | `/dashboard/player` |
| Owner | `/dashboard/owner/turfs`, `/reservations`, `/analytics`, `/new-listing` |
| Admin | `/dashboard/admin/approvals`, `/players`, `/owners`, `/stats` |

</details>

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Preview

<div align="center">
  <img src="docs/preview.webp" alt="LedgerTurf preview" width="90%">
</div>

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Architecture

```mermaid
flowchart LR
  subgraph Client["React SPA (Vite)"]
    UI["Pages and dashboards"] --> RX["Redux Toolkit"]
    RX --> AX["Axios service layer"]
  end
  AX -->|"JWT in header"| API
  subgraph Server["Express API (Vercel serverless)"]
    API["/api routes"] --> MW["protect and authorize"]
    MW --> CT["Controllers"]
    CT --> MD["Mongoose models"]
  end
  MD --> DB[("MongoDB Atlas")]
  CT --> CL["Cloudinary uploads"]
  UI --> GM["Google Maps"]
```

- **API routes:** `/api/auth` (register, login, me), `/api/turfs` (list, create, update, delete, approve), `/api/bookings` (list, create, cancel, unavailable slots), `/api/reviews` and `/api/admin` (stats and user management).
- **Access control:** a `protect` middleware verifies the JWT and `authorize` restricts routes by role. Admin routes require `superAdmin`.
- **Spatial data:** turf locations are stored as GeoJSON with a MongoDB `2dsphere` index. A `$geoWithin` and `$centerSphere` radius search is implemented but disabled in the deployed build for Vercel stability.
- **Deployment:** the frontend and the Express backend run as separate Vercel projects. The backend is exported as a serverless function from `api/index.js`.

<details>
<summary><b>Known gaps</b></summary>

- **Booking race condition:** bookings run an overlap pre-check before a MongoDB transaction writes them. The check is not bound to the transaction session and there is no unique index yet, so two simultaneous requests for the same slot can both succeed.
- **Registration roles:** the public register endpoint accepts a `role` field and the validator allows `superAdmin`, so role assignment should be restricted server-side.

</details>

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Tech Stack

| Layer | Technologies | Purpose |
| :--- | :--- | :--- |
| Frontend | React 18, Vite, Tailwind CSS | Single-page app with utility-first styling |
| State and UI | Redux Toolkit, Framer Motion, React Router, react-hot-toast | State, animation, routing and notifications |
| Maps | Google Maps (`@react-google-maps/api`) | Venue location and map pinning |
| Backend | Node.js, Express | REST API organised by routes, controllers and models |
| Database | MongoDB Atlas, Mongoose | Documents with GeoJSON `2dsphere` index |
| Auth | JWT, bcryptjs, express-validator | Stateless auth, password hashing and input validation |
| Media | Cloudinary, Multer | Listing image uploads |
| Deployment | Vercel | Separate frontend and serverless backend projects |

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Getting Started

**Prerequisites:** Node.js 18 or newer, a MongoDB connection string and optionally a Google Maps key.

```bash
git clone https://github.com/Saji-d/ledgerturf.git
cd ledgerturf
npm run install-all
```

Create `backend/.env` with these variable names:

```env
PORT=5002
MONGO_URI=
JWT_SECRET=
NODE_ENV=development
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5002/api
VITE_GOOGLE_MAPS_API_KEY=
```

Run both servers:

```bash
npm run start-backend          # Express API
npm run dev --prefix frontend  # Vite dev server
```

<details>
<summary><b>Seed demo data (optional)</b></summary>

`backend/seeder.js` creates the demo users, turfs, bookings and reviews used by the live demo. It writes to the database in `MONGO_URI`, so only point it at a database you own.

</details>

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Project Structure

<details>
<summary><b>Show the tree</b></summary>

```text
ledgerturf/
├── api/                 # Vercel serverless entry point
├── backend/
│   ├── seeder.js        # Demo data seeder
│   └── src/
│       ├── config/      # Database connection
│       ├── controllers/ # auth, turf, booking, review, admin
│       ├── middleware/  # auth, validation, upload, errors
│       ├── models/      # User, Turf, Booking, Review
│       ├── routes/
│       └── utils/
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/       # auth, dashboard, turf
│       ├── services/    # Axios API layer
│       └── store/       # Redux Toolkit slices
└── PRODUCTION_GUIDE.md
```

</details>

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Roadmap

- [x] Role-based dashboards for players, owners and admins
- [x] Slot booking with UTC+6 time validation and overlap pre-check
- [x] Admin approval queue for new listings
- [ ] Unique index or atomic slot claim to close the booking race
- [ ] Restrict public registration to the player and owner roles
- [ ] Re-enable the geo radius search in production

<img src="assets/divider.svg" alt="" width="100%">

## ◈ Author

**Sajidur Rahman Sajid**, Full-Stack Developer and AI engineer from Dhaka.

[Portfolio](https://www.sajidur.me) · [LinkedIn](https://www.linkedin.com/in/sajidur-rahman-sajid/) · [GitHub](https://github.com/Saji-d) · [Email](mailto:sajidsajidurrahman99@gmail.com)

<div align="center"><sub>Built for Dhaka's sports community. If you like it, a star helps.</sub></div>
