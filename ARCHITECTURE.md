# SkillDuels Architecture

This document explains the technical architecture and key components of the SkillDuels platform.

## System Overview

SkillDuels is a full-stack web application that enables real-time competitive quiz battles. The system consists of:

1. **Backend Server**: Node.js/Express REST API with Socket.IO for real-time communication
2. **Frontend Client**: React SPA with WebSocket connection
3. **Database**: MongoDB for persistent data storage

## Backend Architecture

### Core Components

#### 1. Express Server (`src/app.js`, `src/index.js`)
- HTTP server for REST API
- Socket.IO server for WebSocket connections
- CORS and cookie configuration
- Middleware pipeline

#### 2. Authentication System
- JWT-based authentication
- Access token (short-lived, 1 day)
- Refresh token (long-lived, 7 days)
- Secure password hashing with bcrypt
- Token verification middleware

**Flow:**
```
Register → Hash password → Create user → Return user data
Login → Verify credentials → Generate tokens → Set cookies → Return user + tokens
Protected Route → Verify JWT → Attach user to request → Continue
```

#### 3. Battle System

**QueueManager Service** (`src/services/QueueManager.js`)
- Manages matchmaking queues per category
- Pairs players automatically
- Removes disconnected players

**BattleEngine Service** (`src/services/BattleEngine.js`)
- Tracks active matches
- Calculates scores (base + speed bonus)
- Determines winners
- Manages match lifecycle

**Flow:**
```
Player joins queue → Wait for opponent → Match found →
Initialize match → Stream questions → Process answers →
Update scores → Declare winner → Award XP/badges
```

#### 4. Socket.IO Events

**Client → Server:**
- `joinQueue`: Player enters matchmaking
- `submitAnswer`: Player answers question
- `endMatch`: Battle concludes

**Server → Client:**
- `matchFound`: Opponent found, start battle
- `liveUpdate`: Opponent score changed
- `endMatch`: Battle results

#### 5. Database Models

**User Model** (`src/models/user.model.js`)
```javascript
{
  fullname, email, password,
  role: ['player', 'host'],
  xp, rank,
  stats: { gamesPlayed, wins, losses },
  badges: []
}
```

**Quiz Model** (`src/models/quiz.model.js`)
```javascript
{
  category, question, options: [],
  correctAnswer, difficulty
}
```

**Battle Model** (`src/models/battle.model.js`)
```javascript
{
  players: [{ user, score }],
  winner, category, status,
  xpAwarded, playedAt
}
```

## Frontend Architecture

### Core Components

#### 1. Context Providers

**AuthContext** (`src/context/AuthContext.jsx`)
- Manages user authentication state
- Provides login, register, logout functions
- Handles token storage
- Fetches current user data

**SocketContext** (`src/context/SocketContext.jsx`)
- Manages Socket.IO connection
- Initializes connection with JWT token
- Provides socket instance to components
- Handles connection status

#### 2. Routing

**Public Routes:**
- `/` - Landing page
- `/login` - Login page
- `/register` - Registration page
- `/leaderboard` - Public leaderboard

**Protected Routes** (require authentication):
- `/dashboard` - Main user dashboard
- `/battle` - Active battle view
- `/profile` - User profile and history
- `/admin` - Admin panel (admin role only)

#### 3. Key Pages

**Dashboard** (`src/pages/Dashboard.jsx`)
- Displays user stats
- Shows category selection
- Initiates matchmaking
- Shows searching status

**Battle** (`src/pages/Battle.jsx`)
- Displays questions one by one
- Shows countdown timer (15s per question)
- Tracks both players' scores
- Shows live updates
- Displays final results

**Profile** (`src/pages/Profile.jsx`)
- Shows user information
- Displays badges earned
- Lists battle history

**Leaderboard** (`src/pages/Leaderboard.jsx`)
- Shows top 10 players
- Displays XP, wins, and ranks
- Public access

**Admin** (`src/pages/Admin.jsx`)
- Form to add new questions
- Category and difficulty selection
- Validation for correct answers

## Real-Time Communication

### WebSocket Flow

1. **Connection**: Client connects with JWT token
2. **Authentication**: Server verifies token
3. **Matchmaking**:
   - Client emits `joinQueue` with category
   - Server adds to queue or pairs immediately
   - Server emits `matchFound` to both players
4. **Battle**:
   - Both clients receive same questions
   - Each answer submission triggers `liveUpdate` to opponent
   - Timer countdown happens client-side
5. **Completion**:
   - Final scores calculated
   - Winner determined
   - XP awarded
   - Battle record saved

### Score Calculation

```javascript
Base Score: 10 points per correct answer
Speed Bonus: Up to 10 additional points
Formula: points = 10 + max(0, 10 - (timeTaken / 1000))
```

### XP & Ranking System

- Winner: +50 XP
- Loser: 0 XP
- Ranks: Novice → Intermediate → Advanced → Expert → Master
- Badges awarded based on achievements (e.g., 5+ wins)

## Security Considerations

1. **Authentication**
   - Passwords hashed with bcrypt (10 rounds)
   - JWT tokens for stateless auth
   - Refresh tokens for extended sessions
   - HTTP-only cookies for token storage

2. **Authorization**
   - Middleware checks for valid JWT
   - Role-based access (admin vs player)
   - Battle history restricted to own data

3. **Input Validation**
   - Required fields checked
   - Email format validated
   - Password confirmation
   - Correct answer must be in options

4. **WebSocket Security**
   - Token verification on connection
   - User attached to socket instance
   - Match integrity checks

## Scalability Considerations

### Current Limitations
- In-memory queue storage (lost on restart)
- Single server instance
- No load balancing

### Future Improvements
1. **Redis for Queue Management**
   - Persistent queue storage
   - Distributed queue across servers
   - Better matchmaking algorithms

2. **Horizontal Scaling**
   - Multiple server instances
   - Socket.IO Redis adapter
   - Load balancer

3. **Database Optimization**
   - Indexing on frequently queried fields
   - Caching leaderboard data
   - Pagination for history

4. **Real-Time Features**
   - Voice chat during battles
   - Spectator mode
   - Tournament brackets

## Development Workflow

1. Backend changes → Test with Postman/Thunder Client
2. Socket events → Test with two browser instances
3. Frontend changes → Hot reload with Vite
4. Database changes → Run seed script
5. Build → `npm run build` in client directory

## Deployment Checklist

- [ ] Set production environment variables
- [ ] Use MongoDB Atlas for production
- [ ] Configure CORS for production domain
- [ ] Set secure JWT secrets (32+ characters)
- [ ] Enable HTTPS
- [ ] Set up error logging
- [ ] Configure rate limiting
- [ ] Set up monitoring
- [ ] Database backups
- [ ] CDN for static assets
