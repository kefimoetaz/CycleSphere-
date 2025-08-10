# CycleSphere – Global Cycling Tracker & News Hub

A comprehensive cycling platform that combines route tracking, community features, and cycling news. Built with modern web technologies for cyclists who want to track their progress, connect with the community, and maintain their bikes.

![CycleSphere](https://img.shields.io/badge/CycleSphere-v1.0.0-blue)
![Next.js](https://img.shields.io/badge/Next.js-14.0-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-20.0-green)
![MongoDB](https://img.shields.io/badge/MongoDB-7.0-green)

## ✨ Features

### 🚴‍♂️ Live Route Tracking
- Real-time GPS tracking with interactive maps
- Detailed metrics: distance, duration, elevation, speed
- Route visualization with Leaflet/Mapbox integration
- Automatic calorie calculation

### 🏆 Community Features
- Global challenges and competitions
- Real-time leaderboards
- Ride sharing and social features
- Achievement system and badges

### 🌤️ Weather Integration
- Real-time weather conditions
- 5-day forecast for route planning
- Weather-based ride recommendations
- Wind and precipitation alerts

### 🔧 Maintenance Tracker
- Bike maintenance scheduling
- Service reminders and notifications
- Maintenance history tracking
- Multi-bike support

## 🛠 Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **TailwindCSS** - Utility-first styling
- **Leaflet** - Interactive maps
- **Socket.io Client** - Real-time updates
- **React Hook Form** - Form management
- **Zustand** - State management

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **Socket.io** - WebSocket server
- **JWT** - Authentication
- **bcryptjs** - Password hashing

### DevOps & Tools
- **TypeScript** - Full-stack type safety
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Concurrently** - Multi-process development

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- MongoDB 5+
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/cyclesphere.git
   cd cyclesphere
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Backend (`backend/.env`):
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/cyclesphere
   JWT_SECRET=your-super-secret-jwt-key
   WEATHER_API_KEY=your-openweathermap-api-key
   WEATHER_API_URL=https://api.openweathermap.org/data/2.5
   ```

   Frontend (optional - defaults provided):
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:5000/api
   NEXT_PUBLIC_SOCKET_URL=http://localhost:5000
   ```

4. **Start MongoDB**
   ```bash
   # Using MongoDB service
   sudo systemctl start mongod
   
   # Or using Docker
   docker run -d -p 27017:27017 --name mongodb mongo:latest
   ```

5. **Start development servers**
   ```bash
   npm run dev
   ```

   This starts:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   - WebSocket server: http://localhost:5000

## 📁 Project Structure

```
cyclesphere/
├── frontend/                 # Next.js application
│   ├── src/
│   │   ├── app/             # App Router pages
│   │   ├── components/      # Reusable components
│   │   ├── contexts/        # React contexts
│   │   └── lib/            # Utilities and API
├── backend/                 # Node.js API server
│   ├── src/
│   │   ├── models/         # MongoDB models
│   │   ├── routes/         # API routes
│   │   ├── middleware/     # Express middleware
│   │   └── socket/         # WebSocket handlers
├── shared/                  # Shared TypeScript types
│   └── src/types/          # Common interfaces
└── docs/                   # Documentation
```

## 🎯 Key Pages & Features

### Dashboard (`/dashboard`)
- Personal cycling statistics
- Recent rides overview
- Active challenges progress
- Quick action buttons

### Ride Tracking (`/track`)
- Live GPS tracking interface
- Real-time statistics display
- Weather conditions
- Start/pause/stop controls

### My Rides (`/rides`)
- Complete ride history
- Detailed ride analytics
- Route visualization
- Performance trends

### Challenges (`/challenges`)
- Browse active challenges
- Join competitions
- View leaderboards
- Track progress

### Maintenance (`/maintenance`)
- Bike maintenance scheduler
- Service reminders
- Maintenance history
- Multi-bike management

## 🔧 Development

### Available Scripts

```bash
# Development
npm run dev              # Start all services
npm run dev:frontend     # Frontend only
npm run dev:backend      # Backend only

# Building
npm run build           # Build all packages
npm run build:frontend  # Build frontend
npm run build:backend   # Build backend
npm run build:shared    # Build shared types

# Production
npm start              # Start production servers
```

### API Endpoints

#### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/users/me` - Get current user

#### Rides
- `GET /api/rides` - Get user rides
- `GET /api/rides/public` - Get public rides
- `POST /api/rides` - Create new ride
- `GET /api/rides/:id` - Get ride details

#### Challenges
- `GET /api/challenges` - Get active challenges
- `POST /api/challenges` - Create challenge
- `POST /api/challenges/:id/join` - Join challenge

#### Weather
- `GET /api/weather?lat=&lng=` - Get weather data

### WebSocket Events

```typescript
// Ride tracking
'ride:start' - Start ride tracking
'ride:update' - Real-time position updates
'ride:end' - End ride tracking

// Challenges
'challenge:update' - Challenge progress updates
'leaderboard:update' - Leaderboard changes
```

## 🌐 Deployment

### Using Docker (Recommended)

```bash
# Build and run with Docker Compose
docker-compose up -d
```

### Manual Deployment

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Set production environment variables**

3. **Deploy to your preferred platform**
   - Frontend: Vercel, Netlify, or any static host
   - Backend: Railway, Render, or any Node.js host
   - Database: MongoDB Atlas or self-hosted

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- OpenWeatherMap for weather data
- Leaflet for mapping functionality
- The cycling community for inspiration

## 📞 Support

For support, email support@cyclesphere.com or join our Discord community.

---

**Happy Cycling! 🚴‍♂️🚴‍♀️**