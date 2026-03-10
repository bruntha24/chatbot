# AI Chatbot Web Application

## Overview

This project is a **full-stack AI chatbot web application** built using a modern JavaScript stack.

The application allows users to interact with an AI assistant through a web interface.
It consists of:

* **Frontend:** React + Vite + TypeScript + Tailwind UI
* **Backend:** Node.js + Express API
* **Communication:** REST API using Axios / Fetch
* **Architecture:** Frontend → Backend → AI Processing Layer

The system is designed to support **contextual AI responses** and can be extended to integrate with LLM APIs such as **Gemini, OpenAI, or other AI models**.

---

# Project Architecture

```
chatbot/
│
├── frontend/                 # React + Vite frontend
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
│
├── backend/                  # Node.js Express backend
│   ├── server.js
│   ├── package.json
│   └── python/               # AI processing scripts (if used)
│
├── .gitignore
└── README.md
```

---

# Tech Stack

## Frontend

* React 18
* Vite
* TypeScript
* TailwindCSS
* Radix UI
* React Router
* React Query
* React Hook Form
* Recharts
* Lucide Icons
* Zod validation

## Backend

* Node.js
* Express.js
* CORS
* Body Parser
* Node Fetch
* Child Process (for Python execution)

---

# Key Features

* Interactive chatbot interface
* Modern responsive UI
* API-based architecture
* Modular frontend components
* Express REST API backend
* Cross-origin communication (CORS enabled)
* Extensible AI backend support

---

# Prerequisites

Before running the project, install the following:

### Node.js

Recommended version:

```
Node.js >= 18
```

Check installation:

```bash
node -v
npm -v
```

### Python (Optional)

Required if the project uses Python AI scripts.

```
Python >= 3.9
```

Check:

```bash
python --version
```

---

# Installation

Clone the repository:

```bash
git clone <repository-url>
cd chatbot
```

---

# Install Backend Dependencies

Navigate to backend folder:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

### Backend Dependencies

Main packages used:

```
express
cors
body-parser
node-fetch
child_process
nodemon (dev dependency)
```

---

# Install Frontend Dependencies

Navigate to frontend folder:

```bash
cd ../frontend
```

Install dependencies:

```bash
npm install
```

### Major Frontend Dependencies

```
react
react-dom
react-router-dom
@tanstack/react-query
react-hook-form
zod
lucide-react
recharts
radix-ui
tailwindcss
clsx
class-variance-authority
sonner
```

---

# Running the Application

The project requires **two servers to run simultaneously**.

---

# 1️⃣ Start the Backend Server

Navigate to backend:

```bash
cd backend
```

Run the server:

```bash
npm start
```

or for development mode:

```bash
npm run dev
```

Backend runs on:

```
http://localhost:5000
```

Example API endpoint:

```
POST /api/chat
```

---

# 2️⃣ Start the Frontend Server

Open a new terminal.

Navigate to frontend:

```bash
cd frontend
```

Start development server:

```bash
npm run dev
```

Frontend runs on:

```
http://localhost:5001
```

(Vite may automatically choose another port if 5000 is already in use.)

---

# Application Flow

```
User Message
      │
      ▼
React Frontend (Vite)
      │
      ▼
POST /api/chat
      │
      ▼
Node.js Express Backend
      │
      ▼
AI Processing / Response Generation
      │
      ▼
JSON Response
      │
      ▼
Chatbot UI
```

---

# Environment Configuration

If needed, create environment variables:

```
backend/.env
```

Example:

```
PORT=5000
AI_API_KEY=your_api_key
```

---

# Development Commands

### Frontend

```
npm start
npm run dev
npm run build
npm run preview
```

### Backend

```
npm start
npm run dev
```

---

# Common Issues

### CORS Error

If frontend cannot communicate with backend:

Ensure Express uses CORS middleware:

```javascript
const cors = require("cors");
app.use(cors());
```

---

### Port Already in Use

If Vite shows:

```
Port 5000 is in use
```

It automatically switches to another port (e.g., 5001).

---

# Future Improvements

* Integrate Gemini / OpenAI LLM APIs
* Add conversation memory
* Use vector database (Pinecone / FAISS)
* Authentication system
* Docker deployment
* Streaming AI responses
* Deployment to cloud services

---

# Author

**Satyapriya Sahoo**

LinkedIn
https://www.linkedin.com/in/satyapriya-sahoo/

Portfolio
https://satyapriya07.vercel.app/

---

# License

MIT License
