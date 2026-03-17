# User Authentication System - MEAN Stack

A secure REST API authentication system built with Node.js, Express.js, and MongoDB.

## Features
- User Registration with bcrypt password hashing
- User Login with JWT token generation
- Role-based access control (admin/user)
- Protected routes with JWT middleware
- REST API tested with Postman

## Tech Stack
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT (JSON Web Token)
- bcryptjs

## API Endpoints
- POST /api/auth/register - Register new user
- POST /api/auth/login - Login user
- GET /api/auth/profile - Get user profile (Protected)
- GET /api/auth/admin - Admin only route (Protected)

## Setup
1. Clone the repository
2. Run npm install
3. Add .env file with MONGO_URI and JWT_SECRET
4. Run npm run dev
