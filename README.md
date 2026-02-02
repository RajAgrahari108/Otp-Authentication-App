# OTP Authentication App

This project is a small full-stack application built to demonstrate a simple
OTP-based login flow. The focus of the project is on authentication logic,
API design, and clarity rather than advanced UI or database setup.

---

## What the Project Does

- User enters an email (or phone number)
- Server generates a one-time password (OTP)
- User verifies the OTP
- After 3 wrong attempts, the user is blocked for 10 minutes
- On successful verification, a token is issued and the user is logged in

---

## Tech Stack Used

### Backend
- Java
- Spring Boot
- REST APIs

### Frontend
- React (Vite)
- React Router
- Plain CSS

---

## Design Decisions

- **Spring Boot** was chosen for the backend because it allows quick setup of
  REST APIs with clean separation between controller and service layers.
- OTPs, retry attempts, block timing, and tokens are stored **in memory**
  to keep the project simple and easy to run locally.
- OTP delivery is mocked by printing the OTP in the backend console.
- No database is used, as persistence was not required for this challenge.
- Plain CSS is used instead of UI libraries to keep the UI minimal and readable.

---

## Features Implemented

- OTP-based authentication
- OTP verification
- Maximum 3 incorrect attempts
- Automatic 10-minute block after limit is reached
- Token-based authentication
- Simple and clean UI

---

## Project Structure

- otp-auth-backend/
- otp-auth-frontend/

---

## How to Run the Project

### Backend
1. Open the backend project in Eclipse
2. Run the Spring Boot application
3. Backend will start on : http://localhost:8080
   
### Frontend
1. Navigate to the frontend folder
2. Install dependencies: npm install
3. Start the development server : npm run dev
   
Frontend will run on : http://localhost:5173

---

## API Endpoints

- POST `/auth/request-otp`
- POST `/auth/verify-otp`
- GET `/auth/me`

---

## Assumptions

- OTP expires when a new OTP is generated
- Token is a mock string stored in memory
- Rate limiting beyond OTP attempts is not implemented
- Users are auto-created on first login attempt

---

## Notes

This project is meant for demonstration and evaluation purposes.
The goal was to keep the implementation clear, readable, and easy to run locally.

---

## Author

Rishav Burnwal



   
   
