Wellness App

This is a full-stack wellness session management application built with React and Node.js. The app allows users to browse, create, and manage wellness sessions like meditation, yoga, and other wellness activities.

🏗️ Project Structure:-
wellness-app/
├── backend/           # Node.js Express API server
├── frontend/          # React application
├── node_modules/      # Dependencies
├── SETUP_GUIDE.md     # Detailed setup instructions
└── package.json       # Root package configuration

🚀 Features

•  User Authentication: Secure registration and login with JWT tokens
•  Session Management: Browse, create, and manage wellness sessions
•  Real-time Draft Saving: Auto-save functionality for session creation
•  Responsive Design: Works on desktop and mobile devices
•  Modern UI: Built with React and Tailwind CSS
•  Secure Backend: Express.js with security middleware (helmet, cors, rate limiting)

🛠️ Technology Stack

Backend
•  Node.js with Express.js framework
•  MongoDB with Mongoose ODM
•  JWT for authentication
•  bcryptjs for password hashing
•  Security: Helmet, CORS, rate limiting
•  File uploads: Multer middleware
•  Validation: Express-validator

Frontend
•  React 18 with modern hooks
•  React Router for navigation
•  Axios for API calls
•  React Hook Form with validation
•  Tailwind CSS for styling
•  React Query for data fetching
•  React Toastify for notifications
•  Lucide React for icons

📋 Prerequisites

•  Node.js (v14 or higher)
•  npm (v6 or higher)
•  MongoDB (local installation or MongoDB Atlas)

⚡ Quick Start

1. Set up MongoDB (choose Atlas for cloud or local installation)
2. Configure environment variables in backend/.env:
      PORT=5000
   MONGODB_URI=your-mongodb-connection-string
   JWT_SECRET=your-super-secret-jwt-key
   JWT_EXPIRE=7d
   NODE_ENV=development
   CORS_ORIGIN=http://localhost:3000
3. Start the applications:

      # Terminal 1 - Backend
   cd backend && npm run dev
   
   # Terminal 2 - Frontend  
   cd frontend && npm start

   4. Access the application:
•  Frontend: http://localhost:3000
•  Backend API: http://localhost:5000

📖 Additional Resources

For detailed setup instructions, troubleshooting, and deployment guidance, see the SETUP_GUIDE.md file in the project root.

🎯 Project Status

The application appears to be fully configured with all dependencies installed and ready to run. The setup includes helper scripts (start-wellness-app.ps1 and add-sample-sessions.ps1) to streamline the development process.
