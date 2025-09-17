# Asset Management System - Project Setup Guide

## 1. Development Environment Setup

### 1.1 Prerequisites

Ensure the following software is installed on your development machine:

- **Node.js** (v14.x or later)
- **npm** (v6.x or later) or **yarn** (v1.22.x or later)
- **MongoDB** (v4.4 or later)
- **Git** (v2.x or later)
- **Visual Studio Code** (or preferred code editor)
- **Postman** (for API testing)

### 1.2 Global Dependencies

Install the following global packages:

```bash
npm install -g nodemon typescript ts-node
```

## 2. Project Initialization

### 2.1 Repository Setup

1. Create a new Git repository (if not already created)
2. Clone the repository to your local machine

```bash
git clone <repository-url>
cd asset-management
```

### 2.2 Project Structure

Create the following directory structure:

```
asset-management/
├── client/                 # Frontend React application
├── server/                 # Backend Node.js application
├── docs/                   # Documentation
│   ├── api/                # API documentation
│   └── user/               # User documentation
├── scripts/                # Utility scripts
└── .github/                # GitHub workflows
```

## 3. Backend Setup

### 3.1 Initialize Node.js Project

```bash
cd server
npm init -y
```

### 3.2 Install Dependencies

```bash
npm install express mongoose dotenv cors helmet jsonwebtoken bcrypt express-validator morgan winston multer
npm install --save-dev typescript ts-node @types/node @types/express @types/mongoose @types/cors @types/helmet @types/jsonwebtoken @types/bcrypt @types/multer jest supertest @types/jest ts-jest nodemon
```

### 3.3 TypeScript Configuration

Create a `tsconfig.json` file in the server directory:

```json
{
  "compilerOptions": {
    "target": "es2018",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "**/*.test.ts"]
}
```

### 3.4 Environment Configuration

Create a `.env` file in the server directory:

```
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/asset-management
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=30d
JWT_REFRESH_EXPIRE=90d
```

### 3.5 Create Basic Server Structure

Create the following directory structure in the server/src directory:

```
src/
├── config/             # Configuration files
├── controllers/        # Route controllers
├── middleware/         # Custom middleware
├── models/             # Mongoose models
├── routes/             # API routes
├── services/           # Business logic
├── utils/              # Utility functions
├── types/              # TypeScript type definitions
├── app.ts              # Express application setup
└── server.ts           # Server entry point
```

### 3.6 Setup Scripts in package.json

Update the `package.json` file in the server directory:

```json
{
  "scripts": {
    "start": "node dist/server.js",
    "dev": "nodemon src/server.ts",
    "build": "tsc",
    "test": "jest --detectOpenHandles",
    "test:watch": "jest --watch",
    "lint": "eslint . --ext .ts"
  }
}
```

## 4. Frontend Setup

### 4.1 Create React Application

```bash
cd ../client
npx create-react-app . --template typescript
```

### 4.2 Install Dependencies

```bash
npm install axios react-router-dom redux react-redux redux-thunk @reduxjs/toolkit formik yup material-ui @material-ui/core @material-ui/icons chart.js react-chartjs-2 date-fns
npm install --save-dev @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

### 4.3 Configure Proxy for Development

Update the `package.json` file in the client directory:

```json
{
  "proxy": "http://localhost:5000"
}
```

### 4.4 Create Frontend Structure

Create the following directory structure in the client/src directory:

```
src/
├── assets/             # Static assets (images, fonts, etc.)
├── components/         # Reusable components
│   ├── common/         # Common UI components
│   ├── forms/          # Form components
│   └── layout/         # Layout components
├── hooks/              # Custom React hooks
├── pages/              # Page components
├── redux/              # Redux store setup
│   ├── actions/        # Action creators
│   ├── reducers/       # Reducers
│   ├── slices/         # Redux Toolkit slices
│   └── store.ts        # Store configuration
├── services/           # API service functions
├── types/              # TypeScript type definitions
├── utils/              # Utility functions
└── App.tsx             # Main application component
```

### 4.5 Setup Scripts in package.json

Update the `scripts` section in the client's `package.json` file:

```json
{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "lint": "eslint . --ext .ts,.tsx"
  }
}
```

## 5. Database Setup

### 5.1 Start MongoDB

Ensure MongoDB is running on your local machine:

```bash
# For Windows (if installed as a service)
# MongoDB should be running automatically

# For macOS/Linux
mongod --dbpath /path/to/data/directory
```

### 5.2 Create Database

The database will be created automatically when the application first connects to MongoDB.

### 5.3 Seed Initial Data (Optional)

Create a seed script in the server/src/scripts directory to populate initial data like admin user, default roles, etc.

## 6. Docker Setup (Optional)

### 6.1 Create Dockerfile for Backend

Create a `Dockerfile` in the server directory:

```dockerfile
FROM node:14-alpine

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 5000

CMD ["node", "dist/server.js"]
```

### 6.2 Create Dockerfile for Frontend

Create a `Dockerfile` in the client directory:

```dockerfile
FROM node:14-alpine as build

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=build /usr/src/app/build /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 6.3 Create Docker Compose File

Create a `docker-compose.yml` file in the root directory:

```yaml
version: '3'

services:
  server:
    build: ./server
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production
      - PORT=5000
      - MONGO_URI=mongodb://mongo:27017/asset-management
      - JWT_SECRET=your_jwt_secret_key
      - JWT_EXPIRE=30d
    depends_on:
      - mongo
    networks:
      - app-network

  client:
    build: ./client
    ports:
      - "80:80"
    depends_on:
      - server
    networks:
      - app-network

  mongo:
    image: mongo:4.4
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  mongo-data:
    driver: local
```

## 7. Version Control Setup

### 7.1 Git Configuration

Create a `.gitignore` file in the root directory:

```
# Dependencies
node_modules/

# Build outputs
dist/
build/

# Environment variables
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Logs
logs/
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Editor directories and files
.idea/
.vscode/
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

# OS files
.DS_Store
Thumbs.db
```

### 7.2 Initial Commit

```bash
git add .
git commit -m "Initial project setup"
git push origin main
```

## 8. CI/CD Setup (GitHub Actions)

### 8.1 Create Workflow File

Create a `.github/workflows/main.yml` file:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [14.x]

    steps:
    - uses: actions/checkout@v2
    
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v1
      with:
        node-version: ${{ matrix.node-version }}
    
    - name: Install server dependencies
      run: |
        cd server
        npm ci
    
    - name: Run server tests
      run: |
        cd server
        npm test
    
    - name: Install client dependencies
      run: |
        cd client
        npm ci
    
    - name: Run client tests
      run: |
        cd client
        npm test -- --watchAll=false

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    steps:
    - uses: actions/checkout@v2
    
    - name: Use Node.js 14.x
      uses: actions/setup-node@v1
      with:
        node-version: 14.x
    
    - name: Build server
      run: |
        cd server
        npm ci
        npm run build
    
    - name: Build client
      run: |
        cd client
        npm ci
        npm run build
```

## 9. Documentation Setup

### 9.1 API Documentation

Install Swagger for API documentation in the server directory:

```bash
cd server
npm install swagger-jsdoc swagger-ui-express
npm install --save-dev @types/swagger-jsdoc @types/swagger-ui-express
```

### 9.2 User Documentation

Create initial user documentation in the docs/user directory.

## 10. Getting Started

### 10.1 Start Development Servers

```bash
# Start backend server
cd server
npm run dev

# In a new terminal, start frontend server
cd client
npm start
```

### 10.2 Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api
- API Documentation: http://localhost:5000/api-docs

## 11. Next Steps

1. Implement authentication system
2. Create database models
3. Develop API endpoints
4. Build frontend components
5. Implement core features as outlined in the project plan

## 12. Troubleshooting

### 12.1 Common Issues

- **MongoDB Connection Issues**: Ensure MongoDB is running and the connection string is correct
- **Port Conflicts**: Check if ports 3000 and 5000 are available, or configure different ports
- **Node.js Version**: Ensure you're using a compatible Node.js version (14.x or later)

### 12.2 Getting Help

- Check the project documentation
- Review error logs
- Consult with team members
- Refer to the technical specification document