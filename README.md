# Avio Letovi — Flight Booking & Management System

This project is a web application that simulates a flight booking and management system with real-time features and multiple user roles.

## Live Demo

🔗 [https://project-drs.vercel.app](https://project-drs.vercel.app)

Note: the backend services are hosted on Render's free tier, so the first request after a period of inactivity may take 30–60 seconds to wake up.

Email notifications (such as flight cancellation notifications) are sent through Resend using a free, unverified account. Email delivery is currently restricted to the developer's own verified email address, so other demo accounts may not receive notifications.

Newly created flights are submitted for administrator approval and are not visible to users until approved.

If a flight is rejected, the Manager can review the rejection reason, make the necessary corrections, and resubmit it for approval.

**Test accounts:**
- Manager: `demo.manager@gmail.com` / *(password: 6FLyUkKJ33V$dF_la!)*
- User: `test@gmail.com` / *(password:123)*

## Features

- User registration and login (JWT authentication)
- Role-based access (User, Manager, Admin)
- Flight creation, approval, and cancellation
- Flight search and booking
- Asynchronous ticket processing
- Real-time updates using WebSockets
- Flight rating system
- PDF report generation

## Architecture

- Frontend: React (JavaScript)
- Backend: Python Flask
- Two PostgreSQL databases (users & flights)
- REST API + WebSocket communication
  
The services communicate through REST APIs, while WebSockets provide real-time updates to connected clients.
JWT tokens are uset to authenticate requests and carry user identity and role information between services.

## User Capabilities

- Browse and search flights
- Book tickets
- View purchased flights
- Rate completed flights

## Manager Capabilites

- Create and submit new flights for approval.
- Manage flights they have submitted.
- Review rejected flights and make corrections before resubmitting them.

## Admin
- Reviewing and approving submitted flights.
- Accepting and rejecting flights and providing reasons.
- Managing users and their roles.
- Managing flight-related administrative operations.
   
## Technologies

- Python (Flask)
- React (JavaScript)
- PostgreSQL
- JWT Authentication
- WebSockets

## How to Run the Project

### Backend setup (Flask)
```
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

### Flight Service
```
cd backendFlights
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python flights.py
```

### Frontend (React)
```
cd frontend/vite-project
npm install
npm run dev
```

## Purpose

This project was developed to practice building a distributed system with real-time communication and modern web technologies.

## Screenshots

### Login form
![Login](screenshots/Login.png)

### Registration
![Registration](screenshots/Registration.png)

### Dashboard (Admin/Manager)
![Dashboard](screenshots/Dashboard.png)

### Rating
![Rating](screenshots/Rating.png)

Natasa Jevremov
