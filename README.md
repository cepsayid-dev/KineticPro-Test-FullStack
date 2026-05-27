# Blog Platform - Full Stack Application

A modern full-stack blog platform built with React, Node.js/Express, and JWT authentication.

## 📁 Project Structure

```
ReactJWTNode/
├── Frontend/          (React + Vite)
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── context/
│       └── styles/
├── backend/           (Node.js + Express)
│   ├── server.js
│   ├── package.json
│   ├── .env
│   └── .gitignore
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Frontend Setup
```bash
cd ReactJWTNode\Frontend
npm install
npm run dev
```
Frontend runs at: **http://localhost:5173/**

### Backend Setup
```bash
cd ReactJWTNode\backend
npm install
npm start
```
Backend runs at: **http://localhost:5000/**

### MongoDB Setup
Ensure MongoDB is running before starting the backend.
- For a local database, install MongoDB and run `mongod`.
- For a hosted database, update `backend/.env` with your `MONGODB_URI`.

Example `backend/.env` values:
```env
MONGODB_URI=mongodb://localhost:27017
DB_NAME=blogDb
```

If local MongoDB is not installed, the backend will not connect and needs a valid MongoDB URI.

## 🔐 Demo Credentials

Use these credentials to test the application:

**Email:** demo@example.com  
**Password:** password123

## ✨ Features Implemented

### ✅ Requirement 1: Home Page
- Display all blog posts in a grid layout
- Show title, description, and publication date
- "Read More" button links to full post page
- Category filters and search functionality

### ✅ Requirement 2: User Authentication
- **Registration:** Create new user accounts with validation
- **Login:** Authenticate with email/password
- **JWT Token:** Secure authentication across the app
- **Profile Page:** View user info and published posts
- **Edit/Delete Posts:** Manage your content
- **Protected Routes:** Only logged-in users can access profile

## 🛠️ API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile (protected)
- `POST /api/auth/verify` - Verify JWT token

### Posts
- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get single post
- `GET /api/posts/user/:userId` - Get user's posts
- `POST /api/posts` - Create post (protected)
- `PUT /api/posts/:id` - Update post (protected)
- `DELETE /api/posts/:id` - Delete post (protected)

## 🔑 How JWT Authentication Works

1. User registers/logs in → Backend validates credentials
2. Backend generates JWT token (valid for 7 days)
3. Token returned to frontend → Stored in localStorage
4. Token sent with every API request in Authorization header
5. Backend validates token for protected routes
6. Logout removes token from localStorage

## 🔄 Frontend API Integration

The frontend consumes the backend API using Axios.
- `Frontend/src/services/authService.js` handles auth and user profile requests.
- `Frontend/src/services/postService.js` handles posts and comments CRUD operations.
- Protected routes automatically send the JWT in `Authorization: Bearer <token>` via Axios request interceptor.

The app uses:
- `GET /api/posts` and `GET /api/posts/:id` to display posts
- `GET /api/posts/:id/comments` to display comments
- `POST /api/posts` and `POST /api/posts/:id/comments` to create content
- `PUT /api/posts/:id` and `PUT /api/comments/:id` to edit content
- `DELETE /api/posts/:id` and `DELETE /api/comments/:id` to remove content

## 🧪 Testing the Application

### Test Registration
1. Go to **http://localhost:5173/register**
2. Create a new account
3. Automatically logged in and redirected to home

### Test Login
1. Go to **http://localhost:5173/login**
2. Use demo credentials or your registered account
3. Click "Sign In"
4. Access profile by clicking your avatar

### Test Profile Page
1. After logging in, click your avatar in the header
2. Click "👤 My Profile"
3. View your posts and statistics
4. Edit or delete your posts

### Test Post Reading
1. Go to home page
2. Click "Read More →" on any blog post
3. View full post details

## 📝 Future Enhancements

- [x] Post creation form
- [x] Post editing functionality
- [x] Comment system
- [ ] User followers system
- [ ] Post likes/reactions
- [x] Database integration (MongoDB)
- [ ] Email verification
- [ ] Password reset functionality
- [ ] User profile editing
- [ ] Admin dashboard

## 🛠️ Tech Stack

**Frontend:**
- React 19
- React Router DOM
- Axios
- JWT-Decode
- CSS3

**Backend:**
- Node.js
- Express.js
- JWT (JSON Web Tokens)
- bcryptjs (Password hashing)
- CORS

## 📄 Notes

- The backend is now integrated with MongoDB for persistent storage
- Data persists across server restarts when MongoDB is running
- For local development, start MongoDB before running the backend
- Update `JWT_SECRET` in `backend/.env` for production
- Keep sensitive values in environment variables only

## 🤝 Getting Help

If you encounter any issues:
1. Ensure both frontend and backend servers are running
2. Check that ports 5173 (frontend) and 5000 (backend) are available
3. Clear localStorage and browser cache if auth issues persist
4. Check browser console (F12) for error messages
5. Check terminal output for backend errors

Happy blogging! 🎉
