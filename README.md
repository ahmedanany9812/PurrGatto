# PurrGatto

PurrGatto is a full-stack web application designed for cat lovers. This repository contains both the frontend client and the backend server.

## Project Structure

This is a monorepo containing two main directories:

- `client/`: The frontend application built with Next.js.
- `server/`: The backend API built with Node.js and Express.

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn
- MongoDB instance (local or Atlas)

### 1. Backend Setup (Server)

Navigate to the server directory:

```bash
cd server
```

Install dependencies:

```bash
npm install
```

Start the server:

```bash
npm start
```

The server will start running (default port is usually 5000 or defined in `.env`).

**Environment Variables:**
Create a `.env` file in the `server` directory and add your configuration (e.g., `MONGO_URI`, `PORT`, `CLOUDINARY_URL`, etc.).

### 2. Frontend Setup (Client)

Navigate to the client directory (open a new terminal):

```bash
cd client
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:3000`.

## Tech Stack

### Client

- **Framework:** Next.js 15 (App Router)
- **UI Library:** Material UI (MUI), React Icons
- **State/Data:** React Query (implied or standard fetch), standard React hooks
- **Styling:** Emotion
- **Animations:** Lottie React

### Server

- **Framework:** Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** Passport.js (Twitter strategy), JWT
- **File Uploads:** Multer, Cloudinary
- **Security:** Argon2 (hashing), Cors

## Deployment

### Deploying Client

The client can be easily deployed to Vercel:

1.  Push this repository to GitHub.
2.  Import the project in Vercel.
3.  Set the `Root Directory` to `client`.
4.  Add environment variables.

### Deploying Server

The server can be deployed to platforms like Render, Heroku, or Railway:

1.  Push this repository to GitHub.
2.  Connect your repository to the hosting service.
3.  Set the `Root Directory` to `server`.
4.  Add environment variables.
