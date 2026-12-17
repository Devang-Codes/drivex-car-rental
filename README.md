:::writing{variant="document" id="73162"}
# 🚗 DriveX — Car Rental Management System

**A Full-Stack Car Rental Platform | React · Node.js · Express · SQLite**

DriveX is a full-stack car rental management application that simplifies vehicle reservations and fleet administration. Customers can create accounts, explore available vehicles, make date-based reservations, and manage their bookings, while administrators can manage fleet inventory and process customer booking requests through a protected dashboard.

<p align="center">

  **🌐 Live Demo:** [Launch DriveX](https://drivex-frontend-mjep.onrender.com)

  **💻 GitHub Repository:** [Devang-Codes/drivex-car-rental](https://github.com/Devang-Codes/drivex-car-rental)

</p>

---

## ✨ Features

### 👤 Customer Features

- **Secure Authentication:** Register and sign in using hashed passwords and JWT authentication.
- **Vehicle Discovery:** Browse, search, filter, and view the available vehicle fleet.
- **Online Reservations:** Submit booking requests with contact details, pickup and return dates, and rental notes.
- **Automatic Price Calculation:** Calculate rental duration and total booking price automatically.
- **Booking Management:** View account-specific booking history and cancel pending requests.
- **Availability Validation:** Server-side date validation and prevention of overlapping reservations.

### 🛡️ Administrator Features

- **Protected Dashboard:** Role-based authorization for administrator access.
- **Fleet Management:** Add, edit, and delete vehicles.
- **Booking Management:** View all customer booking requests and contact details.
- **Booking Status Control:** Approve, reject, cancel, or complete reservations.
- **Vehicle Protection:** Prevent deletion of vehicles associated with active bookings.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite |
| Backend | Node.js, Express.js |
| Database | SQLite |
| Authentication | JWT |
| Password Security | bcryptjs |
| API Architecture | REST API |
| UI | Responsive Design, Dark/Light Theme |

### Key Technical Details

- React + Vite frontend with an Express REST API.
- SQLite database stored under `server/data/`.
- Password hashing using `bcryptjs`.
- Signed JWT access tokens for authentication.
- Responsive interface with dark and light themes.

---

## ⚙️ Requirements

Make sure the following are installed:

- **Node.js:** 20.19+ or 22.12+ recommended.
- **npm:** Version 10 or later.
- **Visual Studio Code:** Recommended code editor.

---

## 🚀 Installation & Setup

Follow these steps to run DriveX locally on Windows.

### 1. Extract and Open the Project

Extract the project ZIP and open the `drivex-car-rental` folder in Visual Studio Code.

### 2. Install Dependencies

Open the VS Code terminal and execute:

```powershell
npm install
```

### 3. Configure Environment Files

Create the frontend and backend environment files:

```powershell
Copy-Item .env.example .env
Copy-Item server/.env.example server/.env
```

### 4. Configure Administrator Credentials

Before starting the backend, open `server/.env` and configure:

- `ADMIN_EMAIL` — Your private administrator email.
- `ADMIN_PASSWORD` — A unique password containing at least 12 characters.
- `JWT_SECRET` — A random secret containing at least 32 characters.

**Important:** Keep these values private. Never share or commit your `server/.env` file to GitHub.

### 5. Start the Backend API

Open Terminal 1 in VS Code:

```powershell
npm run server
```

The backend API runs at:

`http://localhost:5000`

On the first run, the application automatically:

- Creates the SQLite database at `server/data/drivex.sqlite`.
- Seeds the database with sample vehicles.
- Creates the administrator account using your configured private environment values.

### 6. Start the Frontend

Open Terminal 2 in VS Code:

```powershell
npm run dev
```

Open the application in your browser:

**http://localhost:5173**

---

## 🔐 Administrator Account Security

DriveX uses environment-based administrator account configuration.

- The login page does not reveal administrator credentials.
- No hardcoded demo administrator credentials are included in the application.
- Configure `ADMIN_EMAIL` and `ADMIN_PASSWORD` only in the private `server/.env` file.
- On startup, the backend creates or synchronizes the administrator account using those environment values.
- When an existing SQLite database is reused, the application also migrates the old demo administrator account to the newly configured credentials.

**Security reminders:**

- Never publish `server/.env`.
- Never commit database files or administrator credentials.
- The `.gitignore` excludes local environment files and database data.

---

## 📅 Booking Availability Logic

DriveX implements server-side booking conflict prevention to avoid overlapping reservations for the same vehicle.

A reservation occupies a vehicle while its status is:

- `Pending`
- `Approved`

Two reservations conflict when:

```text
Existing Pickup Date < New Return Date

AND

Existing Return Date > New Pickup Date
```

This uses **half-open date intervals**. Therefore, a vehicle returned on a particular date can be rented again starting on that same date.

Additional rules:

- The API validates booking dates before inserting a reservation.
- Pending and approved bookings block overlapping dates.
- Rejected and cancelled bookings no longer block availability.

---

## 🔌 API Overview

The backend exposes REST API endpoints for authentication, vehicle management, and reservations.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create customer account |
| POST | `/api/auth/login` | Public | Sign in |
| GET | `/api/auth/me` | Signed in | Get current account |
| GET | `/api/vehicles` | Public | List vehicles |
| POST | `/api/vehicles` | Admin | Add vehicle |
| PUT | `/api/vehicles/:id` | Admin | Edit vehicle |
| DELETE | `/api/vehicles/:id` | Admin | Delete vehicle |
| GET | `/api/bookings` | Signed in | Own bookings; all bookings for admin |
| POST | `/api/bookings` | Customer | Create reservation request |
| PATCH | `/api/bookings/:id/cancel` | Booking owner | Cancel pending request |
| PATCH | `/api/bookings/:id/status` | Admin | Change booking status |

---

## 🏗️ Production Security Checklist

DriveX is an educational internship and portfolio implementation, not a ready-to-operate rental business.

Before using it in a public production environment, consider implementing:

- Strong, randomly generated `JWT_SECRET`.
- HTTPS for all application traffic.
- A specific and trusted `CLIENT_ORIGIN`.
- Managed persistent database storage and regular backups.
- API rate limiting.
- Email verification and password reset functionality.
- Audit logs for important administrative actions.
- CSRF protections appropriate to the authentication token strategy.
- Comprehensive input validation.
- Application monitoring and privacy/legal controls.

**Known limitations:**

- JWTs are stored in browser `localStorage` in this implementation, making token theft possible if an XSS vulnerability is introduced.
- Payment processing is not implemented.
- This project should be treated as a portfolio application rather than a production-ready commercial rental platform.

---

## 📦 Build & Deployment

### Build the Frontend

Run:

```powershell
npm run build
```

The production frontend is generated in the `dist/` directory.

### Deployment Configuration

The frontend and backend can be deployed separately or configured behind a reverse proxy.

For deployment:

1. Set `VITE_API_URL` to the deployed backend API base URL.
2. Configure the backend's `CLIENT_ORIGIN` with the deployed frontend origin.
3. Configure secure environment variables on the hosting platform.
4. Use managed persistent database storage and backups.

---

## 👨‍💻 Developer

**Developed by Devang Shelar**

- GitHub: [Devang-Codes](https://github.com/Devang-Codes)
- Project Repository: [DriveX — Car Rental Management System](https://github.com/Devang-Codes/drivex-car-rental)
- Live Application: [DriveX Live Demo](https://drivex-frontend-mjep.onrender.com)

---

<p align="center">

  **⭐ If you find this project interesting, consider giving the repository a star!**

  *DriveX — Making vehicle rentals simpler and smarter.*

</p>
:::
