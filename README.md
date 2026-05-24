# Connectify

Connectify is a modern, real-time chat application built with the MERN stack (MongoDB, Express, React, Node.js) and Socket.io for instant messaging. It uses Zustand for global state management, Tailwind CSS + DaisyUI for styling, and JSON Web Tokens (JWT) for secure authentication.

---

## 🚀 Features

- **Real-Time Messaging**: Instant delivery and display of chat messages using Socket.io.
- **Online/Offline User Status**: Visual indicators showing who is currently online.
- **User Authentication**: Secure signup and login with hashed passwords (bcryptjs) and JWT stored in cookies.
- **User Search**: Search for and start a conversation with any registered user.
- **Modern Responsive UI**: Clean, glassmorphic design built with Tailwind CSS and DaisyUI components.
- **Sound Alerts**: Real-time notification sounds on incoming messages.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: React.js (Vite)
- **State Management**: Zustand
- **Styling**: Tailwind CSS & DaisyUI
- **Icons**: React Icons
- **Toast Notifications**: React Hot Toast
- **Socket Communication**: socket.io-client

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB & Mongoose ODM
- **Authentication**: JSON Web Tokens (JWT) & Cookie Parser
- **Real-Time Engine**: Socket.io
- **Password Hashing**: bcryptjs

---

## 📂 Project Structure

```
Connectify/
├── Backend/                 # Express backend source
│   ├── controllers/         # Request handlers (auth, messages, users)
│   ├── db/                  # MongoDB connection logic
│   ├── middleware/          # JWT verification middlewares
│   ├── models/              # Mongoose schemas (User, Message)
│   ├── routes/              # Express API endpoints
│   ├── socket/              # Socket.io backend setup
│   └── server.js            # Entry point for backend server
├── Frontend/                # Vite React frontend source
│   ├── public/              # Static assets
│   ├── src/
│   │   ├── assets/          # Notification sounds & images
│   │   ├── components/      # Reusable UI components
│   │   ├── context/         # Auth & Socket contexts
│   │   ├── hooks/           # Custom React hooks (login, logout, messages)
│   │   ├── pages/           # Page views (Home, Login, Signup)
│   │   ├── store/           # Zustand state store
│   │   ├── App.jsx          # Root component & Routing
│   │   └── main.jsx         # React application entry point
│   ├── package.json         # Frontend dependencies & scripts
│   └── vite.config.js       # Vite configuration (with api proxy)
├── package.json             # Root dependencies & server scripts
└── .env                     # Environment variables
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Node.js (v18+ recommended)
- npm or yarn
- MongoDB Atlas cluster or local MongoDB instance

### 1. Clone the repository
```bash
git clone https://github.com/Esha30/Connectify.git
cd Connectify
```

### 2. Configure Environment Variables
Create a `.env` file in the **root** directory of the project:
```env
PORT=8000
MONGO_DB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

### 3. Install Dependencies
Install packages for both the root (backend) and the frontend:
```bash
# Install backend dependencies
npm install

# Install frontend dependencies
npm install --prefix Frontend
```

### 4. Run the Application

#### In Development Mode:
Start the backend and frontend dev servers concurrently:
```bash
# Start backend server (nodemon)
npm run server

# In a new terminal, start frontend dev server (Vite)
npm run dev --prefix Frontend
```

The frontend application will be running on [http://localhost:3000/](http://localhost:3000/).

#### In Production Mode:
Build the frontend and run the Express app which serves the built static files:
```bash
# Build the frontend and install all modules
npm run build

# Start the application
npm start
```
The server will run on [http://localhost:8000/](http://localhost:8000/) and serve the full application.

---

## 📄 License

This project is licensed under the ISC License.
