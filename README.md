# Client Lead Management System (Mini CRM)

## Overview

The Client Lead Management System (Mini CRM) is a full-stack web application designed to help businesses manage incoming leads from contact forms. It allows administrators to track leads, update their status, add follow-up notes, and monitor conversions through a secure dashboard.

This project was developed as part of the Future Interns Full Stack Web Development Task 2 (2026).

---

## Features

### Lead Management

* Create and store new leads
* Capture lead details:

  * Name
  * Email
  * Phone Number
  * Lead Source

### Lead Tracking

* View all leads in a dashboard
* Update lead status:

  * New
  * Contacted
  * Converted

### Follow-Up Notes

* Add notes for each lead
* Maintain follow-up history

### Search & Filtering

* Search leads by:

  * Name
  * Email
  * Phone Number
  * Source
* Filter leads by status

### Dashboard Analytics

* Total Leads
* New Leads
* Contacted Leads
* Converted Leads

### Authentication

* Secure Admin Login
* JWT-based authentication
* Protected dashboard routes

### Timestamp Tracking

* Track lead creation dates
* Track follow-up note timestamps

---

## Tech Stack

### Frontend

* React.js
* Vite
* Axios
* React Router DOM
* CSS3

### Backend

* Node.js
* Express.js

### Database

* MongoDB Atlas
* Mongoose

### Authentication

* JSON Web Token (JWT)
* bcryptjs

### Deployment

* Frontend: Vercel
* Backend: Render
* Database: MongoDB Atlas

---

## Project Structure

mini-crm/

├── backend/

│   ├── models/

│   ├── routes/

│   ├── middleware/

│   ├── server.js

│   └── package.json

│

├── frontend/

│   ├── src/

│   │   ├── pages/

│   │   ├── services/

│   │   └── App.jsx

│   └── package.json

│

└── README.md

---

## API Endpoints

### Authentication

#### Register Admin

POST /api/auth/register

#### Login Admin

POST /api/auth/login

---

### Leads

#### Create Lead

POST /api/leads

#### Get All Leads

GET /api/leads

#### Update Lead Status

PUT /api/leads/:id/status

#### Add Follow-Up Note

PUT /api/leads/:id/notes

---

## Installation & Setup

### Clone Repository

```bash
git clone https://github.com/fazalmustafa-ops/mini-crm.git
cd mini-crm
```

### Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
JWT_SECRET=YOUR_SECRET_KEY
```

Run backend:

```bash
npm run dev
```

Backend runs on:

```text
http://localhost:5000
```

### Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend folder:

```env
VITE_API_URL=http://localhost:5000/api
```

Run frontend:

```bash
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

## Live Demo

Frontend:

https://mini-crm-seven-iota.vercel.app/login

Backend:

https://YOUR_BACKEND_URL.onrender.com

---

## Future Improvements

* Email notifications
* Lead assignment system
* User roles and permissions
* Export leads to Excel
* Lead activity timeline
* Advanced analytics dashboard
* CRM integrations

---

## Author

Mahammad Fazal Mustafa

Full Stack Developer

---

## License

This project is developed for educational and internship evaluation purposes.
