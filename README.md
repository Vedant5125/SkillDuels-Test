# SkillDuels - Competitive Learning Platform

A real-time quiz battle platform where students compete head-to-head, earn XP, unlock badges, and climb the global leaderboard. Built with the MERN stack and Socket.IO for live gameplay.

## Features

- **Real-Time Battles**: 1v1 quiz matches with live score updates
- **Multiple Categories**: Technical, Aptitude, Logical, and General Knowledge
- **User Profiles**: Track XP, rank, wins, and battle history
- **Global Leaderboard**: See top players worldwide
- **Rewards System**: Earn badges and bonus XP for victories
- **Admin Panel**: Add and manage quiz questions
- **Matchmaking**: Automatic pairing with opponents in selected categories

## Tech Stack

### Backend
- Node.js & Express
- MongoDB with Mongoose
- Socket.IO for real-time communication
- JWT authentication
- bcrypt for password hashing

### Frontend
- React 18
- Vite
- React Router v6
- Socket.IO Client
- Axios
- Context API for state management

## Quick Start

### Prerequisites
- Node.js v16+
- MongoDB running locally or cloud instance

### Backend Setup

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file:
```bash
PORT=5000
MONGODB_URI=mongodb://localhost:27017/skillduels
CORS_ORIGIN=http://localhost:3000
ACCESS_TOKEN_SECRET=your-secret-key-here
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your-refresh-secret-here
REFRESH_TOKEN_EXPIRY=7d
```

3. Seed the database:
```bash
node src/seed.js
```

4. Start the server:
```bash
npm run dev
```

### Frontend Setup

1. Navigate to client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```bash
VITE_API_URL=http://localhost:5000
```

4. Start the development server:
```bash
npm run dev
```

5. Open `http://localhost:3000`

## Testing the Battle System

1. Open two different browsers (or use incognito mode)
2. Register two users
3. Both users select the same category on the Dashboard
4. They will be automatically matched
5. Answer questions and see live score updates
6. Winner is declared when all questions are answered

## API Endpoints

### Authentication
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - Login user
- `POST /api/users/logout` - Logout user
- `GET /api/users/current-user` - Get current user
- `POST /api/users/refresh-token` - Refresh access token

### Battles
- `GET /api/battles/leaderboard` - Get top players
- `GET /api/battles/history` - Get user's battle history

### Quiz
- `GET /api/quiz/start-battle?category=technical` - Get questions for battle
- `POST /api/quiz/add` - Add new question (admin only)

### Socket.IO Events
- `joinQueue` - Join matchmaking queue
- `matchFound` - Match found with opponent
- `submitAnswer` - Submit answer during battle
- `liveUpdate` - Receive opponent score updates
- `endMatch` - Battle ended

## Project Structure

```
project/
├── src/
│   ├── controllers/     # Route handlers
│   ├── models/          # MongoDB schemas
│   ├── routes/          # API routes
│   ├── middlewares/     # Auth & error middleware
│   ├── services/        # Battle logic & matchmaking
│   ├── socket/          # Socket.IO handlers
│   ├── db/              # Database connection
│   ├── app.js           # Express app setup
│   └── index.js         # Server entry point
├── client/
│   └── src/
│       ├── components/  # React components
│       ├── context/     # Context providers
│       ├── pages/       # Page components
│       └── main.jsx     # Frontend entry point
└── package.json
```

## License

MIT