# To use the Apllication Default Login details  
 - Default mail : admin@gmail.com 
 - Default pass: admin
 - Application Link : https://personal-financila-assistan-siddu.netlify.app/
---
# Finance Assistant — Fullstack (MERN)

- A personal finance assistant web app to track income & expenses, upload bank statements/receipts, and view charts and summaries.
- Built with React (frontend), Node.js + Express (backend), and MongoDB (database).

---
# Features 
- User authentication (JWT)
- Create, list, delete transactions
- Filter transactions by date/category
- Upload PDF bank statements or receipts (OCR) → auto-parse into transactions
-  Dashboard with charts:
-  
     Daily income vs. expenses &
     Income/Expenses by category
--- 
# Project Structure
personal-finance-assistant/

├── backend/       # Express + MongoDB API

│   ├── server.js

│   ├── routes/

│   ├── models/

│   └── package.json

├── frontend/      # React app

│   ├── src/

│   ├── public/

│   └── package.json

---

# Prerequisites

- Node.js ≥ 18

- MongoDB Atlas (cloud) or local MongoDB

- npm (comes with Node)

--- 
# Backend Setup (Express + MongoDB)
## 1.Configure environment variables
 1. Create a .env file inside backend/:
 - PORT=5000
- MONGODB_URI=your_mongodb_connection_string
- JWT_SECRET=your_secret_here
- ALLOW_ALL_CORS=true
- SERVE_FRONTEND=false

 ## 2. Install & run
 - cd backend
- npm install
- npm run dev   # dev with nodemon
- Backend will run at:
  http://localhost:5000

---

# Frontend Setup (React)
## 1. Configure environment variables

- Create .env file inside frontend/:
- REACT_APP_API_URL=http://localhost:5000/api
- In production (Netlify), replace with your Render backend URL:
- REACT_APP_API_URL=https://your-backend.onrender.com/api

## 2. Install & run
- cd frontend
- npm install
- npm start
- Frontend will run at:
 http://localhost:3000




