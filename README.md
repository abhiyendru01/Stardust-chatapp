# Stardust Chat App – Realtime Messaging with AI & Theme Support

A full-stack chat application built on the MERN stack with a focus on real-time
communication, practical design, and scalability. It ships PWA support,
customizable themes via DaisyUI, voice/video calling, and profession-based AI
assistants that extend it beyond casual chatting.

> **License notice:** This project is distributed under a **Proprietary License**
> (see [`LICENSE`](./LICENSE)). All rights reserved. You may not copy, modify,
> redistribute, or reuse any part of this codebase without explicit written
> permission from the owner. The setup guide below is provided for authorized
> development and deployment only.

---

## Features

- **User Authentication** – JWT-based login/signup
- **Direct and Group Messaging**
- **Real-Time Chat** powered by Socket.IO
- **Voice & Video Calling** via Agora RTC
- **AI Chat Assistants** tailored to specific domains:
  - Doctor
  - Lawyer
  - Chartered Accountant (CA)
- **Theme Support** using DaisyUI (light, dark, cyberpunk, and more)
- **PWA Support** – installable on mobile/desktop
- **Media Sharing** – images and files via Cloudinary
- **Push Notifications** – Web Push (VAPID) + Firebase Cloud Messaging
- **Seen/Delivered Indicators**
- **Online/Offline Status**
- **Edit/Delete Messages**
- **Responsive Search for Users & Conversations**
- **Fully Responsive Layout** with Dark/Light Mode Toggle

---

## Tech Stack

### Frontend
- Vite + React 18
- Zustand (state management)
- Tailwind CSS + DaisyUI
- Framer Motion (animations)
- Socket.IO Client
- React Router
- Agora RTC SDK (voice/video)
- Firebase (web push)
- PWA setup (Service Worker + Manifest)

### Backend
- Node.js + Express.js
- MongoDB with Mongoose
- Socket.IO server
- Agora Access Token (call token generation)
- JSON Web Tokens for auth
- Multer + Cloudinary for media handling
- web-push + firebase-admin for push notifications
- DigitalOcean AI inference endpoint for AI assistants

---

## Project Structure

```
Stardust-chatapp/
├── backend/
│   ├── src/
│   │   ├── controllers/   # Route handlers (auth, message, ai, call, ...)
│   │   ├── lib/           # db, socket, cloudinary, firebaseAdmin, utils
│   │   ├── middleware/    # Auth / request middleware
│   │   ├── models/        # Mongoose schemas
│   │   ├── routes/        # Express routers
│   │   ├── seeds/         # Seed scripts
│   │   ├── utils/         # Helpers (push, vapid, ...)
│   │   └── index.js       # Server entry point
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/    # UI components
│   │   ├── pages/         # Route pages
│   │   ├── store/         # Zustand stores (auth, chat, theme)
│   │   ├── services/      # API clients
│   │   ├── lib/           # Axios, helpers
│   │   └── socket.js      # Socket.IO client
│   └── package.json
└── package.json           # Root build/start scripts
```

---

## Prerequisites

- **Node.js** >= 18 (tested on Node 22)
- **npm** >= 9
- **MongoDB** – a local instance, Docker container, or a MongoDB Atlas cluster
- Accounts/keys for optional features:
  - **Cloudinary** – image/file uploads
  - **Agora** – voice/video calling
  - **DigitalOcean AI** – AI assistants
  - **Firebase** – push notifications

---

## Installation

Clone the repository and install dependencies for both the backend and frontend.

```bash
git clone https://github.com/Abhishek764/Stardust-chatapp.git
cd Stardust-chatapp

# Install backend dependencies
npm install --prefix backend

# Install frontend dependencies
npm install --prefix frontend
```

### 1. Start MongoDB

Pick one option.

**Docker (recommended for local dev):**

```bash
docker run -d --name stardust-mongo -p 27017:27017 mongo:7
```

**Local install:** start your `mongod` service on the default port `27017`.

**MongoDB Atlas:** create a free cluster and copy its connection string into
`MONGODB_URI` below.

### 2. Configure environment variables

Create `backend/.env`:

```env
PORT=5001
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/stardust
JWT_SECRET=replace_with_a_long_random_string

# Web Push (VAPID) — generate a pair, see note below
VAPID_PUBLIC_KEY=your_vapid_public_key
VAPID_PRIVATE_KEY=your_vapid_private_key

# Media uploads (optional, required for image/file sharing)
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_SECRET_KEY=

# Voice/video calling (optional)
AGORA_APP_ID=
AGORA_APP_CERTIFICATE=

# AI assistants (optional)
DO_API_ENDPOINT=
DO_API_KEY=
```

> **Generate VAPID keys** (required — the server sets VAPID details at startup):
>
> ```bash
> node -e "const w=require('web-push');const k=w.generateVAPIDKeys();console.log(k.publicKey,'\n',k.privateKey)"
> ```
>
> Run this from the `backend/` directory after installing dependencies, then
> paste the output into `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY`.

Create `frontend/.env.development`:

```env
VITE_BACKEND_URL=http://localhost:5001
VITE_AGORA_APP_ID=your_agora_app_id
```

> **Never commit real secrets.** `.env*` files are git-ignored. Each environment
> should use freshly generated keys.

### 3. Run the app

Open two terminals.

```bash
# Terminal 1 — backend (auto-reload via nodemon)
npm run dev --prefix backend

# Terminal 2 — frontend (Vite dev server)
npm run dev --prefix frontend
```

- Frontend: http://localhost:5173
- Backend API + Socket.IO: http://localhost:5001
- Health check: http://localhost:5001/keep-alive

---

## Production Build

The root `package.json` wires the full build and start.

```bash
# Install both workspaces and build the frontend
npm run build

# Start the backend, which serves the built frontend in production
NODE_ENV=production npm start
```

In production (`NODE_ENV=production`) the backend serves the static frontend
bundle from `frontend/dist` and falls back to `index.html` for client-side
routing.

---

## Available Scripts

| Location    | Command             | Description                                   |
|-------------|---------------------|-----------------------------------------------|
| root        | `npm run build`     | Install both workspaces, build frontend       |
| root        | `npm start`         | Start backend (serves frontend in production) |
| `backend/`  | `npm run dev`       | Start backend with nodemon (hot reload)       |
| `backend/`  | `npm start`         | Start backend with node                       |
| `frontend/` | `npm run dev`       | Start Vite dev server                         |
| `frontend/` | `npm run build`     | Build frontend for production                 |
| `frontend/` | `npm run preview`   | Preview the production build                  |
| `frontend/` | `npm run lint`      | Run ESLint                                     |

---

## Troubleshooting

- **Server crashes on start with a VAPID error** – `VAPID_PUBLIC_KEY` /
  `VAPID_PRIVATE_KEY` are missing or malformed. Generate a valid pair (see above).
- **`MongoDB connection error`** – confirm MongoDB is running and `MONGODB_URI`
  is reachable. With Docker, check `docker ps` for the `stardust-mongo` container.
- **Image/file uploads fail** – Cloudinary credentials are not set.
- **Calls don't connect** – Agora credentials are missing or the App Certificate
  does not match the App ID.

---

## Contributing

This is a proprietary project. External contributions are accepted only with
prior written permission from the owner. If you are an authorized collaborator:

1. Create a feature branch: `git checkout -b feature/your-change`
2. Keep commits focused and descriptive.
3. Run `npm run lint --prefix frontend` before opening a PR.
4. Open a pull request describing the change and how it was tested.

For permissions or inquiries, contact: **hello@abhiyendru.space**

---

## License

Proprietary. All rights reserved. See [`LICENSE`](./LICENSE) for the full terms.
