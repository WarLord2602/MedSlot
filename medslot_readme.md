# MedSlot — Full-Stack Doctor Appointment Booking & Management Platform

**MedSlot** is a full-stack healthcare appointment booking and clinic management web application built with the **MERN stack** (`MongoDB`, `Express.js`, `React`, `Node.js`), **Tailwind CSS**, **Cloudinary**, and **Razorpay**. It features three dedicated role-based portals—**Patient**, **Doctor**, and **Admin**—enabling real-time slot scheduling, online payments, and end-to-end appointment management.

---

## Live Architecture

* **Patient Portal:** Deployed on **Vercel** (`frontend/`)
* **Admin & Doctor Dashboard:** Deployed on **Vercel** (`admin/`)
* **REST API & Backend Server:** Deployed on **Render** (`backend/`)
* **Database & Media Storage:** **MongoDB Atlas** & **Cloudinary**

---

## Key Features

### Patient Portal (`frontend`)
* **Doctor Discovery & Filtering:** Browse all registered doctors or filter dynamically by medical specialty (General Physician, Gynecologist, Dermatologist, Pediatricians, Neurologist, Gastroenterologist).
* **Real-Time Slot Booking:** Interactive 7-day calendar and time-slot selector that automatically prevents double-booking of already reserved slots.
* **Online & Cash Payments:** Integrated **Razorpay** checkout with server-side signature verification alongside a pay-at-clinic option.
* **Appointment & Profile Management:** View upcoming or cancelled bookings, cancel appointments (automatically freeing the doctor's time slot), and update personal profile details and avatar.
* **Unified Portal Access:** Direct redirection from the Patient Login/Sign-Up screen to the Doctor/Admin portal.

### Doctor Portal (`admin` — Doctor Role)
* **Doctor Dashboard:** Track total earnings, completed/scheduled appointments, unique patient count, and latest bookings.
* **Appointment Actions:** Mark appointments as completed or cancel bookings directly from the schedule table.
* **Profile & Availability Control:** Toggle live booking availability and update consultation fees and clinic address.

### Admin Portal (`admin` — Admin Role)
* **System Overview:** Monitor total doctors, total appointments, registered patients, and recent bookings across the platform.
* **Doctor Onboarding:** Add new doctors with profile photo uploads (via **Multer** + **Cloudinary**), specialty, degree, experience, fees, and clinic address.
* **Global Schedule & Availability:** Manage all platform appointments, cancel bookings, and toggle any doctor's availability status.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Admin UI** | React (Vite), React Router DOM, Tailwind CSS, Axios, React Toastify |
| **Backend & API** | Node.js, Express.js, JWT (`jsonwebtoken`), Bcrypt, Validator |
| **Database** | MongoDB Atlas, Mongoose |
| **Payments & Media** | Razorpay Node/Web SDK, Cloudinary, Multer |
| **Deployment** | Vercel (Frontend & Admin), Render (Backend) |

---

## Project Structure

```text
MedSlot/
├── backend/                  # Express.js REST API & MongoDB models
│   ├── config/               # MongoDB & Cloudinary connection configs
│   ├── controllers/          # Business logic (admin, doctor, user, payment)
│   ├── middlewares/          # JWT auth guards (authAdmin, authDoctor, authUser) & Multer
│   ├── models/               # Mongoose schemas (doctorModel, userModel, appointmentModel)
│   ├── routes/               # Express route definitions
│   └── server.js             # Entry point
├── frontend/                 # Patient-facing React + Vite application
│   ├── public/               # Static assets & favicon
│   ├── src/
│   │   ├── assets/           # Branding logos & specialty icons
│   │   ├── components/       # Navbar, Header, SpecialityMenu, TopDoctors, Banner, Footer
│   │   ├── context/          # AppContext (auth, doctors, currency, date formatting)
│   │   └── pages/            # Home, Doctors, Appointment, Login, MyAppointments, MyProfile, About, Contact
│   └── vercel.json           # SPA client-side routing rewrite rules
└── admin/                    # Unified Admin & Doctor React + Vite dashboard
    ├── public/               # Static assets & favicon
    ├── src/
    │   ├── assets/           # Admin branding & UI icons
    │   ├── components/       # Navbar, Sidebar
    │   ├── context/          # AdminContext, DoctorContext, AppContext
    │   └── pages/            # Login, Admin (Dashboard, AllAppointments, AddDoctor, DoctorsList), Doctor (DoctorDashboard, DoctorAppointments, DoctorProfile)
    └── vercel.json           # SPA client-side routing rewrite rules
```

---

## Local Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/WarLord2602/MedSlot.git
cd MedSlot
```

### 2. Backend Setup (`/backend`)
```bash
cd backend
npm install
```
Create a `.env` file inside `backend/`:
```env
PORT=4000
MONGODB_URI=your_mongodb_atlas_connection_string
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_api_secret
ADMIN_EMAIL=admin@medslot.com
ADMIN_PASSWORD=your_admin_password
JWT_SECRET=your_jwt_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
CURRENCY=INR
```
Start the backend server:
```bash
npm run server
```

### 3. Admin & Doctor Panel Setup (`/admin`)
```bash
cd ../admin
npm install
```
Create a `.env` file inside `admin/`:
```env
VITE_BACKEND_URL=http://localhost:4000
```
Start the admin panel:
```bash
npm run dev
```

### 4. Patient Frontend Setup (`/frontend`)
```bash
cd ../frontend
npm install
```
Create a `.env` file inside `frontend/`:
```env
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
VITE_ADMIN_URL=http://localhost:5174
```
Start the patient frontend:
```bash
npm run dev
```

---

## API Overview

| Prefix | Access | Key Endpoints |
| :--- | :--- | :--- |
| `/api/user` | Public / Patient JWT | `/register`, `/login`, `/get-profile`, `/update-profile`, `/book-appointment`, `/appointments`, `/cancel-appointment`, `/payment-razorpay`, `/verifyRazorpay` |
| `/api/doctor` | Public / Doctor JWT | `/list`, `/login`, `/appointments`, `/complete-appointment`, `/cancel-appointment`, `/dashboard`, `/profile`, `/update-profile` |
| `/api/admin` | Admin JWT | `/login`, `/add-doctor`, `/all-doctors`, `/change-availability`, `/appointments`, `/cancel-appointment`, `/dashboard` |

---

## License

This project is open-source and available under the [MIT License](LICENSE).