# YouTube Clone – MERN Stack (Capstone Project)

## 📌 Project Overview

This project is a **YouTube-style video sharing web application** developed as a **Capstone Project for Full Stack Development** using the **MERN Stack (MongoDB, Express.js, React, Node.js)**.

The application allows users to register, authenticate, create their own channels, upload videos via URLs, watch videos, and interact through comments, closely simulating core YouTube functionality.

---

## 🔗 Project Links

- **GitHub Repository:**\
  [https://github.com/kavish55/youtube-clone-mern]

> Note: The project can be fully executed and tested locally as well.

---

## 🎯 Project Objectives

- Build a complete **full-stack web application**
- Implement **RESTful APIs** using Express
- Apply **JWT-based authentication and authorization**
- Design scalable **MongoDB schemas with Mongoose**
- Develop a modular and responsive frontend using **React (Vite)**
- Integrate frontend and backend with proper API handling

---

## 🚀 Key Features

### 🔐 Authentication

- User registration and login
- Secure password hashing
- JWT-based authentication
- Protected API routes

### 📺 Channel Management

- Create and manage personal channels
- View channel profile and videos
- Channel-based video listing

### 🎬 Video Management

- Upload videos using video URLs
- Add title, description, thumbnail, and category
- Homepage video feed
- Dedicated watch page with video player

### 💬 Comments System

- Add comments on videos
- Edit and delete own comments
- Real-time comment rendering

### 🔍 Search & Navigation

- Search videos by title
- Sidebar-based navigation
- Header with search bar
- Custom error and fallback pages

### 🎨 UI & UX

- Clean and responsive layout
- Dark / light theme support
- Reusable UI components
- Optimized routing

---

## 🛠️ Tech Stack

| Layer            | Technologies               |
| ---------------- | -------------------------- |
| Frontend         | React (Vite), React Router |
| Backend          | Node.js, Express.js        |
| Database         | MongoDB, Mongoose          |
| State Management | Redux Toolkit              |
| Authentication   | JWT, bcrypt                |
| API Handling     | Axios                      |
| Styling          | CSS, Tailwind Utilities    |
| Tooling          | Docker, ESLint             |

---

## 📂 Project Structure

```
YouTube_Clone/
│
├── client/                     # Frontend (React + Vite)
│   ├── public/                 # Static assets
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── hooks/              # Custom React hooks
│   │   ├── lib/                # API & helpers
│   │   ├── routes/             # App routes/pages
│   │   ├── state/              # Redux store & slices
│   │   ├── utils/              # Utility functions
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── router.jsx
│   │   └── index.css
│   └── vite.config.js
│
├── server/                     # Backend (Node + Express)
│   ├── controllers/            # Business logic
│   ├── models/                 # Mongoose schemas
│   ├── routes/                 # API routes
│   ├── middlewares/            # Auth & validation
│   ├── utils/                  # Helpers (JWT, env, response)
│   ├── lib/                    # Error codes & constants
│   ├── seed.js                 # Database seeding
│   ├── docker-compose.yml
│   ├── index.js                # App entry point
│   └── .env.example
│
├── .gitignore
└── README.md
```

---

## ▶️ How to Run Locally

### ✅ Prerequisites

- Node.js (v18 or higher)
- MongoDB (local or Atlas)
- npm or yarn

---

### 🔧 Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the `server` folder:

```env
DB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5100
```

Start the backend server:

```bash
npm start
```

Backend will run at:

```
http://localhost:5100
```

---

### 🎨 Frontend Setup

```bash
cd client
npm install
npm run dev
```

Frontend will run at:

```
http://localhost:5173
```

---

## 📌 Usage Flow

1. Register a new user
2. Login using credentials
3. Create your personal channel
4. Upload videos using video URLs
5. Browse videos on homepage
6. Search videos
7. Watch videos and add comments
8. Manage channel and content

---

## ⚠️ Limitations

- Video upload is URL-based only (no file upload)
- Subscription feature is UI-level only
- Security is basic (educational purpose)
- Not production-ready

---

## 👨‍💻 Author

**Ashaar Kavish**\
BCA Graduate\
Capstone Project – Full Stack Development

---

## 📄 Declaration

This project is developed strictly for **educational and academic purposes** as part of a Internshala capstone submission. It is not intended for commercial or production use.

