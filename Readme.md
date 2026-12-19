# MediBook: Doctor Appointment System API

REST API for a doctor appointment platform. Patients browse approved doctors and book appointments with online payment. Doctors manage their profile and appointment status. Admins approve doctors and oversee users and bookings.

The matching front end is in [MediBook-Doctor_Appointment_System_UI](https://github.com/MuhammadYaafay/MediBook-Doctor_Appointment_System_UI).

## Features

- Registration and login with JWT authentication and bcrypt password hashing
- Three roles: patient, doctor, admin, enforced by middleware
- Doctor listing and profile pages, with profile updates for doctors (image upload via Cloudinary)
- Appointment booking, listing and cancellation
- Stripe Checkout payment flow with payment verification
- Admin dashboard stats, doctor approval, user list, appointment list and cancellation
- Request validation with express-validator

## Tech stack

Node.js, Express 5, MySQL (mysql2 with plain SQL queries), JWT, bcryptjs, Stripe, Cloudinary, dotenv.

## Screenshots

_Screenshots and a short demo video will be added here._

## Run it locally

Prerequisites: Node.js 18+ and MySQL 8.

```bash
git clone https://github.com/MuhammadYaafay/MediBook-Doctor_Appointment_System_API.git
cd MediBook-Doctor_Appointment_System_API
npm install
cp .env.example .env   # then fill in your own values
```

Create a MySQL database, then run the schema in `migrations/2025-04-11-initial-setup.sql`. Optionally load `seeders/2025-04-11-initial-setup-seeder.sql` for sample rows (its passwords are placeholders, so register real users through the API to log in).

```bash
npm run dev   # starts the API with nodemon
```

The server listens on `PORT` from your `.env`.

## Environment variables

See `.env.example`. Never commit your real `.env`.

| Variable | Purpose |
|---|---|
| PORT | Server port |
| DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME | MySQL connection |
| JWT_SECRET_KEY | Secret used to sign JWTs |
| STRIPE_SECRET_KEY, STRIPE_PUBLISHER_KEY, STRIPE_WEBHOOK_SECRET | Stripe payments |
| CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET | Doctor image uploads |
| ADMIN_EMAIL, ADMIN_USERNAME, ADMIN_PASSWORD | Admin account settings |
| DOMAIN | Front-end URL used for payment redirects |

## API overview

Base path `/api`.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/profile`, `POST /auth/logout` |
| Doctors | `GET /doctor`, `GET /doctor/:id`, `PUT /doctor/profile`, `GET /doctor/appointments/list`, `PATCH /doctor/appointments/:id/status` |
| Appointments | `POST /appointments/create`, `POST /appointments/verify-payment`, `GET /appointments/user`, `PATCH /appointments/:id/cancel` |
| Admin (admin only) | `GET /admin/dashboard`, `GET /admin/doctors/pending`, `PATCH /admin/doctors/:id/approve`, `GET /admin/users`, `GET /admin/appointments`, `PATCH /admin/appointments/:id/cancel` |

## Project note

Built as a personal project to practise a layered Express API (routes, controllers, middleware, validation) with role-based access and payments.
