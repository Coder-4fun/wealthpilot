# WealthPilot - Stock Market & Investment Platform

A comprehensive stock market and investment platform focused on the Indian market, built with modern technologies and best practices.

## Features

- **User Authentication**: Secure JWT-based authentication with OTP verification
- **Stock Market Data**: Real-time and historical market data
- **Trading**: Paper trading and real trading capabilities
- **Portfolio Management**: Track investments and performance
- **AI-Powered Insights**: Get personalized investment recommendations
- **Mobile & Web**: Cross-platform support

## Tech Stack

### Backend
- Node.js with TypeScript
- Express.js
- PostgreSQL
- Redis
- TypeORM
- JWT Authentication

### Frontend (Web)
- React.js
- Next.js
- Tailwind CSS
- Redux Toolkit
- Chart.js

### Mobile
- React Native
- Redux Toolkit

### DevOps
- Docker
- GitHub Actions
- AWS (for production)

## Getting Started

### Prerequisites

- Node.js 16+
- npm 8+ or yarn
- PostgreSQL 13+
- Redis 6+
- Git

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/yourusername/wealthpilot.git
   cd wealthpilot
   ```

2. Install dependencies
   ```bash
   # Install backend dependencies
   cd backend
   npm install

   # Install web dependencies
   cd ../web
   npm install

   # Install mobile dependencies
   cd ../mobile
   npm install
   ```

3. Set up environment variables
   - Copy `.env.example` to `.env` in both `backend` and `web` directories
   - Update the variables according to your environment

4. Start the development servers
   ```bash
   # Start backend
   cd backend
   npm run dev

   # In a new terminal, start web
   cd web
   npm run dev
   ```

## Project Structure

```
wealthpilot/
├── backend/           # Backend API server
├── mobile/           # React Native mobile app
└── web/              # Next.js web application
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please read our [contributing guidelines](CONTRIBUTING.md) to get started.
