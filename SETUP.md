# SkillDuels Setup Guide

Complete setup guide for the SkillDuels platform.

## Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

## Backend Setup

1. Navigate to the project root:
```bash
cd project
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```bash
PORT=5000
MONGODB_URI=mongodb://localhost:27017/skillduels
CORS_ORIGIN=http://localhost:3000
ACCESS_TOKEN_SECRET=your-access-token-secret-here
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your-refresh-token-secret-here
REFRESH_TOKEN_EXPIRY=7d
```

4. Seed the database with sample questions:
```bash
node src/seed.js
```

5. Start the backend server:
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

## Frontend Setup

1. Navigate to the client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the client directory:
```bash
VITE_API_URL=http://localhost:5000
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## Testing the Application

1. Open `http://localhost:3000` in two different browsers or incognito windows
2. Register two different user accounts
3. Both users should navigate to the Dashboard
4. Both users select the same category (e.g., "General Knowledge")
5. They will be matched automatically and the battle will begin
6. Answer questions and see live score updates
7. After all questions are answered, the winner will be declared

## Admin Panel

To add new quiz questions:

1. Register an account with role "host" or update an existing user's role to "admin" in MongoDB
2. Login and navigate to `/admin`
3. Fill in the question form and submit

## Features to Test

- User registration and login
- Dashboard with user stats
- Category selection and matchmaking
- Real-time quiz battles
- Live score updates
- Global leaderboard
- User profile with battle history
- Admin panel for adding questions

## Troubleshooting

### Socket Connection Issues
- Ensure the backend server is running
- Check that CORS_ORIGIN in backend .env matches the frontend URL
- Verify the Socket.IO connection in browser console

### Database Connection
- Make sure MongoDB is running
- Check the MONGODB_URI in the .env file
- Run the seed script to populate initial questions

### Authentication Issues
- Clear browser cookies and local storage
- Check that JWT secrets are set in .env
- Verify tokens are being sent in API requests

## Project Structure

```
project/
├── src/
│   ├── controllers/     # Request handlers
│   ├── models/          # MongoDB schemas
│   ├── routes/          # API routes
│   ├── middlewares/     # Auth & error handling
│   ├── services/        # Battle logic
│   ├── socket/          # Socket.IO handlers
│   └── db/              # Database connection
├── client/
│   └── src/
│       ├── components/  # Reusable components
│       ├── context/     # Auth & Socket contexts
│       ├── pages/       # Page components
│       └── main.jsx     # Entry point
└── package.json
```

## Production Deployment

For production deployment:

1. Set NODE_ENV=production
2. Use a cloud MongoDB instance (MongoDB Atlas)
3. Deploy backend to services like Heroku, Railway, or Render
4. Deploy frontend to Vercel, Netlify, or similar
5. Update CORS_ORIGIN and API URLs accordingly
6. Use secure JWT secrets (at least 32 characters)
