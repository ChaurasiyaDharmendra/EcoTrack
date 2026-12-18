# EcoTrack - Smart Carbon Footprint Tracking Platform

EcoTrack is a MERN Stack web application that helps users track their daily carbon emissions, understand their carbon footprint, and monitor their environmental impact.

Users can record everyday activities, calculate their CO2 emissions, view category-wise statistics, and track weekly and monthly emission trends through interactive dashboard charts.

## Live Demo

- Frontend: https://ecotrack-dharmendra.vercel.app/
- Backend API: https://ecotrack-backend-4zo7.onrender.com/
- GitHub Repository: https://github.com/ChaurasiyaDharmendra/EcoTrack

## Features

- User Authentication: Secure signup, login, and password reset via OTP using JWT authentication.
- Dashboard: View total CO2 emissions and total recorded activities.
- Carbon Tracker: Add and manage daily carbon-emitting activities.
- Emission Calculation: Automatically calculate CO2 emissions using predefined emission factors.
- Category-wise Tracking: Track emissions across six categories:
  - Transport
  - Electricity
  - Food
  - Waste Management
  - Water
  - Lifestyle
- Weekly Emission Chart: Visualize emissions over the last seven days.
- Monthly Emission Chart: Analyze emission trends over the last six months.
- Goals: Manage personal carbon reduction goals.
- Challenges: Explore environmental challenges.
- User Profile: View and update profile information.
- Responsive Design: User-friendly interface for different screen sizes.

## Tech Stack

### Frontend
- React.js, JavaScript, HTML5, CSS3, Vite

### Backend
- Node.js, Express.js, REST API

### Database
- MongoDB, Mongoose

### Authentication, Email and Tools
- JSON Web Token (JWT), bcrypt.js, Resend SDK (for OTP emails)
- Git and GitHub, VS Code, Code0 Extension, Postman

### Deployment
- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas

## Application Architecture

EcoTrack follows a simple client-server architecture:

1. Frontend (React + Vite): Handles user pages, login/reset forms, and dashboard charts. It talks to the backend using VITE_API_URL.
2. Backend (Node.js + Express): Provides REST APIs for auth, carbon tracking, goals, challenges, dashboard stats, and profile updates. Protected routes use JWT middleware.
3. Database (MongoDB Atlas + Mongoose): Stores user details, hashed password-reset tokens, activities, emission factors, goals, and challenges.
4. Email Service (Resend): Sends password-reset OTP emails when a user forgets their password.

## Screenshots

- Login Page: ![Login Page](screenshots/login.png)
- Sign Up Page: ![Sign Up Page](screenshots/signup.png)
- Dashboard Overview: ![Dashboard Overview](screenshots/dashboard.png)
- Carbon Tracker: ![Carbon Tracker](screenshots/carbon-tracker.png)
- Goals: ![Goals](screenshots/goals.png)
- Challenges: ![Challenges](screenshots/screenshotschallenges.png)
- Profile: ![Profile](screenshots/profile.png)

## Project Structure

EcoTrack/
├── backend/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── seedData.js
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── index.html
├── screenshots/
│   ├── login.png
│   ├── signup.png
│   ├── dashboard.png
│   ├── carbon-tracker.png
│   ├── goals.png
│   ├── screenshotschallenges.png
│   └── profile.png
└── README.md

## Installation and Setup

### 1. Clone the Repository

git clone https://github.com/ChaurasiyaDharmendra/EcoTrack.git
cd EcoTrack

### 2. Backend Setup

cd backend
npm install

Create a .env file inside the backend folder:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
RESEND_API_KEY=your_resend_api_key
FROM_EMAIL=your_verified_sender_email

Start the backend server:

npm run dev

### 3. Frontend Setup

Open another terminal:

cd frontend
npm install

Create a .env file inside the frontend folder:

VITE_API_URL=http://localhost:5000/api

Start the frontend:

npm run dev

Now open http://localhost:5173 in your browser.

## Environment Variables

- PORT: Backend server port
- MONGO_URI: MongoDB Atlas connection string
- JWT_SECRET: Secret key for JWT authentication
- RESEND_API_KEY: Resend API key used to send password-reset OTP emails
- FROM_EMAIL: Sender email address configured in Resend for outgoing emails
- VITE_API_URL: Backend API base URL

Important: Never upload .env files or database credentials to GitHub.

## AI Development Experience (Code0 VS Code Extension)

During development and review of this project, I used the Code0 VS Code Extension (frigga.code0) to help with security fixes, debugging, and documentation.

1. Securing the Password Reset Flow
   - How Code0 helped: Reviewed the reset logic and helped switch to hashed, single-use reset tokens so tokens cannot be reused after a password change.
   - What I verified: Tested the full Forgot Password, OTP email, and Reset Password flow locally on MongoDB Atlas and confirmed login worked with the new password.
   - Outcome: Safer password reset functionality working end-to-end.

2. Lazy Initialization of Resend Email SDK
   - How Code0 helped: Updated the Resend setup so it initializes only when needed instead of crashing the server at startup if the email key is missing.
   - What I verified: Restarted the backend with npm run dev and confirmed OTP emails still get delivered properly.
   - Outcome: Smooth server startup across local and deployed environments.

3. Environment Variables and README Documentation
   - How Code0 helped: Helped check all required .env variables in the backend and frontend and document them clearly in README.md.
   - What I verified: Cross-checked variable names with my local .env and made sure no secrets or .env files are tracked by Git.
   - Outcome: Clear setup guide for anyone running the project.

4. Troubleshooting Local MongoDB DNS Error (querySrv ECONNREFUSED)
   - How Code0 helped: Identified that the querySrv ECONNREFUSED error was caused by a local DNS resolution issue on my network rather than a bug in the app code.
   - What I verified: Tested local connectivity using a temporary DNS fix and kept that local workaround out of the final repository code.
   - Outcome: Verified working app locally while keeping backend/server.js clean for deployment.

## How It Works

1. A user creates an account and logs in.
2. The user records daily activities in Carbon Tracker.
3. The backend fetches the corresponding emission factor.
4. CO2 emission is calculated using the activity quantity and emission factor.
5. The data is stored in MongoDB.
6. The dashboard fetches and displays total and category-wise emissions.
7. Weekly and monthly charts visualize the user's emission history.

## Project Objective

The main objective of EcoTrack is to make people aware of their everyday carbon footprint and encourage environmentally responsible habits. By tracking daily activities and monitoring emission trends, users can better understand their environmental impact and work towards reducing it.

## Developer

Dharmendra Chaurasiya
B.Tech - Information Technology
Chhatrapati Shahu Ji Maharaj University, Kanpur

- GitHub: https://github.com/ChaurasiyaDharmendra
- LinkedIn: https://www.linkedin.com/
