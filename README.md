# Real-Time Video Conferencing Application

A full-stack video conferencing web application supporting peer-to-peer video calls, real-time chat, and screen sharing — built with WebRTC, Socket.IO, React, Node.js, Express, and MongoDB.

---

## Features

- **P2P Video & Audio Calls** — Low-latency peer-to-peer communication using WebRTC with sub-200ms latency
- **Real-Time Chat** — In-meeting text chat powered by Socket.IO
- **Screen Sharing** — Share your screen during an active call
- **User Authentication** — Secure login and registration with protected routes
- **Meeting History** — All sessions, call durations, and participant logs stored in MongoDB
- **User Dashboard** — View past meetings, call history, and session analytics
- **Unique Meeting URLs** — Each meeting gets a shareable URL for instant join

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, React Router, CSS |
| Backend | Node.js, Express.js |
| Real-Time | WebRTC, Socket.IO |
| Database | MongoDB |
| Deployment | Render |

---

## Project Structure

```
Video_Conference/
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── landing.jsx        # Landing page
│   │   │   ├── authentication.jsx # Login / Register
│   │   │   ├── home.jsx           # Dashboard
│   │   │   ├── history.jsx        # Call history
│   │   │   └── VideoMeet.jsx      # Core meeting room
│   │   ├── contexts/
│   │   │   └── AuthContext.jsx    # Auth state management
│   │   └── App.js                 # Route definitions
│   └── package.json
├── backend/
│   ├── routes/                    # API routes
│   ├── models/                    # MongoDB schemas
│   └── server.js                  # Express + Socket.IO server
└── README.md
```

---

## Setup & Installation

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)

### 1. Clone the repository
```bash
git clone https://github.com/Saivignesh67/Video_Conference.git
cd Video_Conference
```

### 2. Backend setup
```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend:
```bash
npm start
```

### 3. Frontend setup
```bash
cd frontend
npm install
npm start
```

The app will run at `http://localhost:3000`

---

## Application Routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/auth` | Login / Register |
| `/home` | User dashboard |
| `/history` | Call history |
| `/:url` | Meeting room (dynamic URL) |

---

## How It Works

1. User registers/logs in via the `/auth` page
2. From the dashboard (`/home`), a new meeting URL is generated
3. Share the URL with participants — they join directly via `/:url`
4. WebRTC handles peer-to-peer media negotiation; Socket.IO manages signaling
5. After the call, the session is logged to MongoDB and viewable in `/history`

---

## WebRTC & Socket.IO Architecture

```
Peer A  ──[offer/answer via Socket.IO]──  Peer B
   │                                          │
   └──────── WebRTC P2P Media Stream ─────────┘
                  (video/audio/screen)
```

- **Signaling**: Socket.IO handles SDP offer/answer exchange and ICE candidates
- **Media**: WebRTC streams video, audio, and screen share directly between peers
- **Chat**: Text messages routed through Socket.IO rooms

---

## Deployment

The backend is deployed on **Render**. To deploy your own instance:

1. Push your code to GitHub
2. Create a new Web Service on [Render](https://render.com)
3. Set the build command to `npm install` and start command to `npm start`
4. Add your environment variables in Render's dashboard

---

## Screenshots

> Add screenshots of your landing page, meeting room, and dashboard here.  
> Tip: Use `![Dashboard](./screenshots/dashboard.png)` after adding images to the repo.

---

## Future Enhancements

- Multi-party calls (SFU architecture with mediasoup)
- Recording meetings to cloud storage
- Virtual backgrounds
- End-to-end encryption
- Mobile app (React Native)

---

## Author

**P. Sai Vignesh**  
[GitHub](https://github.com/Saivignesh67) · [LinkedIn](https://www.linkedin.com/in/sai-vignesh-potnuru-413129275/)
