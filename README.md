# 🎟️ Cohesity Catalyst Tour – Event Registration Platform

A full-stack event registration and administration platform developed for the **Cohesity Catalyst Tour: Mumbai**.

The application streamlines event management through an interactive landing page, attendee registration system, contact form, and an admin dashboard for managing registrations and tracking attendee approval statuses.

## ✨ Features

### 👥 Attendee Features

- **Event Landing Page** – Interactive event website featuring event information, agenda, venue, and navigation.
- **Registration System** – Collects attendee details such as name, corporate email, company, job title, phone number, country, and inviter.
- **Form Validation** – Validates user inputs on both frontend and backend.
- **Corporate Email Validation** – Restricts event registration to valid corporate email addresses.
- **Duplicate Prevention** – Prevents multiple registrations using the same email address.
- **Registration Confirmation** – Displays a success screen after successful submission.
- **Calendar Integration** – Allows attendees to add event details to their calendars.
- **Contact Form** – Enables visitors to send messages and queries to the event team.
- **CAPTCHA Verification** – Integrates Cloudflare Turnstile to protect contact form submissions.

### 📊 Admin Dashboard

- **Registration Management** – View and manage all submitted attendee registrations.
- **Registration Overview** – Displays attendee details, company, job role, country, inviter, and registration date.
- **Search Functionality** – Search registrations by name, company, email, or inviter.
- **Status Filtering** – Filter registrations by All, Pending, Approved, and Disapproved.
- **Approval Management** – Approve or disapprove attendee registrations.
- **Delete Records** – Remove disapproved registration records.
- **Email Integration** – Supports automated email communication through EmailJS.
- **Error Logging** – Records server-side errors for troubleshooting.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript, Vite |
| UI Frameworks | Material UI, Bootstrap, CSS |
| Routing | React Router |
| Icons | React Icons |
| Maps | Leaflet, React Leaflet |
| Backend | Node.js, Express.js |
| Data Storage | JSON Database (db.json) |
| Email Integration | EmailJS, Web3Forms |
| CAPTCHA | Cloudflare Turnstile |
| Security | Helmet, CORS, Input Validation |
| Development Tools | ESLint, npm |

## 📁 Project Structure

```text
Cohesity/
│
├── public/
│   ├── _redirects
│   ├── favicon.svg
│   └── icons.svg
│
├── src/
│   │
│   ├── Components/
│   │   ├── Agenda/
│   │   ├── ContactModal/
│   │   ├── Footer/
│   │   ├── Header/
│   │   ├── Hero/
│   │   ├── Info/
│   │   ├── InfoBox/
│   │   ├── Map/
│   │   ├── Register/
│   │   └── Splash/
│   │
│   ├── Dashboard/
│   │   └── Admin/
│   │
│   ├── assets/
│   │
│   ├── utils/
│   │   ├── db.js
│   │   └── validation.js
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── db.json
├── server.js
├── logger.js
├── package.json
├── vite.config.js
└── vercel.json
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Dead-jpg/Cohesity.git

cd Cohesity
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=3001

VITE_API_URL=http://localhost:3001

# Cloudflare Turnstile
TURNSTILE_SECRET
