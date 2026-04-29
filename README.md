# Notes Management App

This project is a full-stack web application for managing notes. It allows users to register, log in, and manage their own notes with secure access and full CRUD functionality.

---

## What this project does

* Allows users to create an account and log in securely
* Creates, updates, and deletes notes (CRUD operations)
* Stores notes in a database and links them to individual users
* Protects routes using JWT authentication
* Ensures users can only access and modify their own notes
* Provides search functionality for filtering notes

---

## Project structure

### Backend (`backend/`)

* `server.js` → main server entry point
* `config/db.js` → database connection (MongoDB)
* `models/` → database schemas (User, Note)
* `routes/` → API endpoints (auth, notes)
* `middleware/auth.js` → authentication and protected routes

---

### Frontend (`frontend/`)

* `src/components/` → UI components (Home, Login, Register, Navbar, NoteModal)
* `App.jsx` → main application component
* `main.jsx` → React entry point
* `assets/` → static assets

---

## Technologies Used

### Backend:

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT (Authentication)
* bcrypt (Password hashing)

### Frontend:

* React (Vite)
* React Router
* Axios
* Tailwind CSS

---

## How to run

### Backend:

```bash
cd backend
npm install
npm run dev
```

### Frontend:

```bash
cd frontend
npm install
npm run dev
```

---

## Notes

* This project was built as a full-stack MERN application
* It demonstrates authentication, API development, and database integration
* JWT is used for secure authentication and protected routes
* MongoDB is used for storing user data and notes
* The application focuses on CRUD operations and user-specific data handling
