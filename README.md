# AI-Powered Course Generation Platform - Full Stack Web Application

This is a full-stack web application built using React/Vite, Node.js/Express, and MongoDB, designed to enable users to create custom courses with AI-generated content. The platform generates structured learning modules from user prompts using Large Language Models (LLMs).

## Features
- React/Vite for fast frontend development and optimized build processes
- Node.js/Express for robust backend API development
- MongoDB for flexible data storage and management
- LLM Integration for AI-powered course content generation
- RESTful API with full CRUD operations for courses, modules, and lessons
- Custom Express Middleware for enhanced security, input validation, and error handling
- Multi-format Support for diverse content types (text, video, MCQ lesson blocks)
- JSON Parsing & Validation for AI-generated content integrity
- Cloud Deployment on Vercel (frontend) and Render (backend) for scalable hosting

## Table of Contents
- Installation
- Configuration
- Usage
- Technologies Used
- API Integration
- Project Structure
- Deployment
- Contributing
- License

## Installation

### Prerequisites
- Node.js >= 16.x
- npm or yarn
- MongoDB (local or cloud instance)

### Clone the repository
git clone https://github.com/your-username/ai-course-platform.git
cd ai-course-platform

### Install dependencies
For the frontend:
cd client
npm install

For the backend:
cd server
npm install

### Set up environment variables
Create a .env file in the server directory with the following variables:

MONGODB_URI=<your-mongodb-connection-string>
PORT=5000
LLM_API_KEY=<your-llm-api-key>
JWT_SECRET=<your-jwt-secret>

Create a .env file in the client directory with the following variables:

VITE_API_BASE_URL=http://localhost:5000

### Database Setup
Ensure you have MongoDB running locally or have a cloud MongoDB instance. The application will automatically create the necessary collections.

### Run the application
To start the backend server:
cd server
npm run dev

To start the frontend development server:
cd client
npm run dev

Visit the app at http://localhost:5173 (or the port specified by Vite).

## Configuration

### LLM Integration
The platform integrates with Large Language Models for content generation. Configure your preferred LLM API key in the server environment variables.

### MongoDB
The application uses MongoDB for data persistence. Set up your MongoDB connection string in the server environment variables.

## Usage

### Creating a Course
1. User Prompt: Enter a topic or learning objective to generate a course
2. AI Content Generation: The platform uses LLMs to create structured course content
3. Content Customization: Edit and refine the AI-generated content as needed
4. Multi-format Lessons: Add text, video, and MCQ blocks to your courses
5. Save and Publish: Save your course and make it available to learners

### Course Management
- View all created courses in a dashboard
- Edit existing course content
- Delete courses
- Preview courses before publishing

## Technologies Used
- Frontend: React, Vite, TailwindCSS (or other styling solution)
- Backend: Node.js, Express.js
- Database: MongoDB with Mongoose ODM
- Authentication: JWT (or alternative based on implementation)
- API: RESTful architecture with CRUD operations
- AI Integration: Large Language Model API (OpenAI, Anthropic, or similar)
- Deployment: Vercel (frontend), Render (backend)
- Validation: Custom JSON parsing and validation middleware

## API Integration

### RESTful API Endpoints
- GET /api/courses - Retrieve all courses
- POST /api/courses - Create a new course
- GET /api/courses/:id - Retrieve a specific course
- PUT /api/courses/:id - Update a course
- DELETE /api/courses/:id - Delete a course
- POST /api/generate - Generate course content using AI

### Middleware
Custom Express middleware implemented for:
- API security and authentication
- Input validation and sanitization
- Centralized error handling
- JSON parsing for AI-generated content

## Project Structure

ai-course-platform/
├── client/                 # React/Vite frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── utils/         # Utility functions
│   │   └── styles/        # CSS or Tailwind configuration
│   └── package.json
├── server/                # Node.js/Express backend
│   ├── models/            # MongoDB models
│   ├── routes/            # API routes
│   ├── middleware/        # Custom middleware
│   ├── controllers/       # Route controllers
│   ├── utils/             # Utility functions
│   └── package.json
└── README.md

## Deployment

### Frontend Deployment (Vercel)
1. Connect your repository to Vercel
2. Set build command: npm run build
3. Set output directory: dist
4. Configure environment variables in Vercel dashboard

### Backend Deployment (Render)
1. Connect your repository to Render
2. Set build command: npm install
3. Set start command: npm start
4. Configure environment variables in Render dashboard
5. Ensure MongoDB connection is properly configured

## Contributing
We welcome contributions to this project! If you have any ideas, suggestions, or issues, feel free to submit a pull request or open an issue.

Steps to Contribute:
1. Fork the repository.
2. Create a new branch (git checkout -b feature/your-feature).
3. Make your changes and commit them (git commit -m 'Add new feature').
4. Push to the branch (git push origin feature/your-feature).
5. Create a new Pull Request.

## License
This project is licensed under the MIT License.