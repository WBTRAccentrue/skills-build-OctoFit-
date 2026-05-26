# OctoFit Tracker - Multi-Tier Application

Modern fitness tracking application built with React 19, Node.js/Express, and MongoDB.

## Project Structure

```
octofit-tracker/
├── frontend/          # React 19 + Vite frontend
│   ├── src/
│   ├── package.json
│   └── vite.config.js
└── backend/          # Node.js + Express + TypeScript backend
    ├── src/
    ├── dist/
    ├── package.json
    ├── tsconfig.json
    └── .env.example
```

## Ports Configuration

- **Frontend**: http://localhost:5173 (React Vite dev server)
- **Backend API**: http://localhost:8000 (Express server)
- **MongoDB**: mongodb://localhost:27017 (MongoDB instance)

## Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- MongoDB running locally on port 27017

### Frontend Setup

```bash
cd octofit-tracker/frontend
npm install
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Backend Setup

```bash
cd octofit-tracker/backend

# Create .env file from example
cp .env.example .env

# Install dependencies
npm install

# Start development server
npm run dev
```

The backend will be available at `http://localhost:8000`

To build for production:
```bash
npm run build
npm start
```

## Technology Stack

### Frontend
- React 19
- Vite (build tool)
- JavaScript/TypeScript

### Backend
- Node.js with Express
- TypeScript
- Mongoose (MongoDB ODM)
- Nodemon (development)
- ts-node (TypeScript execution)

### Database
- MongoDB (local instance on port 27017)

## Available Scripts

### Frontend
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm preview` - Preview production build

### Backend
- `npm run dev` - Start development server with auto-reload
- `npm run build` - Compile TypeScript to JavaScript
- `npm start` - Run compiled production build
- `npm test` - Run tests

## API Health Check

Once the backend is running, you can verify it's working:

```bash
curl http://localhost:8000/api/health
# Response: { "status": "Server is running" }
```
