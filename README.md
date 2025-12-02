# Sample CI/CD Project

A complete CI/CD pipeline demonstration using Node.js, GitHub Actions, and Railway.

## Features

- **Express.js API** with health checks and sample endpoints
- **Automated Testing** with Jest
- **CI/CD Pipeline** using GitHub Actions
- **Automatic Deployment** to Railway

## API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check
- `GET /api/users` - Sample users data

## Local Development

```bash
# Install dependencies
npm install

# Run in development mode
npm run dev

# Run tests
npm test

# Start production server
npm start
```

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment:

1. **On Push/PR**: Runs automated tests
2. **On Main Branch**: Deploys to Railway automatically

## Deployment

This project is configured for Railway deployment. Connect your GitHub repository to Railway for automatic deployments on every push to main.

## Tech Stack

- Node.js
- Express.js
- Jest (Testing)
- GitHub Actions (CI/CD)
- Railway (Hosting)