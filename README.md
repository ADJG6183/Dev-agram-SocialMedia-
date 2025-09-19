# Social Media App

A simple social media application built with React frontend and Express.js backend, featuring authentication and CRUD operations.

## Features

- **Authentication**: User registration, login, and logout
- **CRUD Operations**: Create, read, update, and delete posts
- **Social Features**: Like posts, add comments
- **Modern UI**: Built with Material-UI for a clean, responsive design
- **Security**: JWT-based authentication with password hashing

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing
- express-validator for input validation

### Frontend
- React
- Material-UI (MUI)
- React Router for navigation
- Axios for API calls
- Context API for state management

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (running locally or MongoDB Atlas)
- npm or yarn

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd social-media-app
```

2. Install backend dependencies:
```bash
npm install
```

3. Install frontend dependencies:
```bash
npm run install-client
```

4. Set up environment variables:
   - Copy `.env` file and update the values:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/socialmedia
   JWT_SECRET=your_jwt_secret_key_here_change_this_in_production
   ```

5. Start MongoDB (if running locally):
```bash
mongod
```

## Running the Application

### Development Mode (Both Frontend and Backend)
```bash
npm run dev
```

This will start:
- Backend server on http://localhost:5000
- Frontend development server on http://localhost:3000

### Production Mode
```bash
# Build the frontend
npm run build

# Start the backend server
npm start
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Posts
- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create new post (protected)
- `PUT /api/posts/:id` - Update post (protected)
- `DELETE /api/posts/:id` - Delete post (protected)
- `POST /api/posts/:id/like` - Like/unlike post (protected)
- `POST /api/posts/:id/comments` - Add comment to post (protected)

## Project Structure

```
social-media-app/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── context/       # React Context for state management
│   │   ├── services/      # API service functions
│   │   └── App.js         # Main App component
├── models/                 # MongoDB models
├── routes/                 # Express routes
├── middleware/             # Custom middleware
├── server.js              # Express server
├── package.json
└── README.md
```

## Usage

1. **Register**: Create a new account with username, email, and password
2. **Login**: Sign in with your credentials
3. **Create Posts**: Share your thoughts with the community
4. **Interact**: Like posts and add comments
5. **Manage**: Edit or delete your own posts
6. **Profile**: View and update your profile information

## Security Features

- Password hashing with bcryptjs
- JWT token-based authentication
- Protected routes for authenticated users only
- Input validation and sanitization
- CORS configuration

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

