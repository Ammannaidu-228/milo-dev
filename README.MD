# 💬 Milo — Moments In, Let's Out

![Milo Application](client/public/screenshot-for-readme.png)

**Milo** is a production-ready, full-stack real-time chat application where moments are shared and connections are made. Built with modern web technologies, featuring JWT authentication, Socket.IO real-time messaging, email integration, and a beautiful warm-themed UI designed for meaningful conversations.

[![Live Demo](https://img.shields.io/badge/demo-live-success)](https://milo.ammannaidu.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 🎯 Project Overview

**Milo** (Moments In, Let's Out) is a modern chat platform focused on meaningful connections and moment-sharing. The application showcases production-grade full-stack development with emphasis on:
- **Real-time Architecture**: WebSocket infrastructure with Socket.IO for instant messaging
- **Security First**: JWT authentication with HTTP-only cookies, CORS configuration, rate limiting
- **Modern DevOps**: Monorepo structure with split deployment strategy (CDN + persistent server)
- **Production Ready**: Environment management, health checks, error handling, and monitoring hooks

**Perfect for**: Demonstrating technical depth to hiring managers, showcasing full lifecycle development, and serving as a reference architecture for real-time applications.

---

## ✨ Key Features

### Core Functionality
- 🔐 **Custom JWT Authentication** — Secure, HTTP-only cookie-based auth with email/password login
- ⚡ **Real-Time Messaging** — Instant message delivery via Socket.IO with connection state management
- 👥 **Online Presence** — Live user status indicators showing who's available to chat
- 📧 **Welcome Emails** — Automated onboarding emails when users create accounts
- 🖼️ **Image Uploads** — Profile pictures and media sharing via Cloudinary CDN
- 🔔 **Notifications** — Sound alerts and typing indicators (with user toggle)
- 🛡️ **API Rate Limiting** — Arcjet-powered protection against abuse and spam
- 🎨 **Warm Design Theme** — Inviting orange/coral gradient UI that emphasizes connection

### Technical Highlights
- 📱 **Responsive Design** — Mobile-first UI built with Tailwind CSS + DaisyUI
- 🔄 **State Management** — Client-side state with Zustand for predictable updates
- 🗄️ **MongoDB Persistence** — Scalable NoSQL database with Mongoose ODM
- 🚀 **Split Deployment** — Frontend on Vercel (edge), backend on Render/Railway (persistent)
- 🏥 **Health Checks** — Monitoring endpoints for uptime validation
- 🌐 **CORS & Cookies** — Production-ready cross-origin configuration

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **React** (Vite) | Component framework with fast HMR |
| **Tailwind CSS** | Utility-first styling |
| **DaisyUI** | Pre-built UI components |
| **Zustand** | Lightweight state management |
| **Axios** | HTTP client with interceptors |
| **Socket.IO Client** | Real-time WebSocket connection |

### Backend
| Technology | Purpose |
|------------|---------|
| **Node.js (ESM)** | JavaScript runtime |
| **Express** | RESTful API framework |
| **Socket.IO** | WebSocket server |
| **MongoDB (Mongoose)** | Database & ODM |
| **JWT** | Stateless authentication |
| **Cloudinary** | Image storage & CDN |
| **Resend** | Transactional email service |
| **Arcjet** | Rate limiting & security |

### DevOps
- **Vercel**: Frontend hosting (serverless edge)
- **Render/Railway**: Backend hosting (persistent Node.js)
- **GitHub Actions**: CI/CD potential (see roadmap)

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm
- MongoDB instance (local or Atlas)
- Cloudinary account (free tier)
- Resend API key or Gmail app password

### Local Development

1. **Clone and Install**
```bash
git clone https://github.com/Ammannaidu-228/milo-dev.git
cd milo-dev

# Install dependencies
npm install --prefix client
npm install --prefix server
```

2. **Environment Setup**

Create `server/.env`:
```env
PORT=3000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/milo
JWT_SECRET=your_super_secret_jwt_key_change_in_production

CLIENT_URL=http://localhost:5173

# Email (choose one)
RESEND_API_KEY=re_xxxxxxxxxxxx
# OR
EMAIL_APP_PASSWORD=your_gmail_app_password
EMAIL_FROM=noreply@milo.ammannaidu.dev
EMAIL_FROM_NAME=Milo

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Optional
ARCJET_KEY=your_arcjet_key
ARCJET_ENV=development
```

Create `client/.env`:
```env
VITE_API_URL=http://localhost:3000
```

3. **Run Development Servers**
```bash
# Terminal 1: Backend
npm run dev --prefix server

# Terminal 2: Frontend
npm run dev --prefix client
```

4. **Verify Setup**
- Frontend: http://localhost:5173
- Backend health: http://localhost:3000/hello

---

## 📦 Production Deployment

### Recommended: Split Deployment (Vercel + Render)

**Why this approach?**
Socket.IO requires persistent connections, making serverless functions unsuitable. By hosting the static frontend on Vercel's edge network and the backend on a traditional Node.js host, we get the best of both worlds: fast global asset delivery and reliable WebSocket connections.

#### Step 1: Deploy Backend (Render)

1. Create new **Web Service** on [Render](https://render.com)
2. Connect GitHub repository
3. Configure service:
   - **Root Directory**: `server`
   - **Build Command**: `npm install`
   - **Start Command**: `node src/server.js`
4. Add environment variables (all from `server/.env` above)
   - **Critical**: Set `CLIENT_URL` to your Vercel URL (e.g., `https://chatify.vercel.app`)
   - **Critical**: Set `NODE_ENV=production`
5. Deploy and note your backend URL (e.g., `https://chatify-api.onrender.com`)

#### Step 2: Deploy Frontend (Vercel)

1. Import repository on [Vercel](https://vercel.com)
2. Configure project:
   - **Framework Preset**: Vite
   - **Root Directory**: `client`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
3. Add environment variable:
   - `VITE_API_URL` = `https://your-render-backend.onrender.com`
4. Deploy

Your live app will be available at a URL like `https://milo.vercel.app` or your custom domain `https://milo.ammannaidu.dev`

#### Step 3: Verify Cross-Origin Setup

The server automatically configures:
- `sameSite: 'none'` and `secure: true` for cookies (required for cross-domain)
- CORS origin from `CLIENT_URL` environment variable
- `credentials: true` for cookie transmission

Test authentication flow to confirm cookies work across domains.

---

## 🧪 Testing & Verification

### Health Check
```bash
curl https://milo-api.ammannaidu.dev/hello
# Expected: {"message":"Server is running"}
```

### API Endpoints
```bash
# Signup
curl -X POST https://milo-api.ammannaidu.dev/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"fullName":"John Doe","email":"john@example.com","password":"securepass123"}'

# Login
curl -X POST https://milo-api.ammannaidu.dev/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"securepass123"}' \
  -c cookies.txt

# Get profile (authenticated)
curl https://milo-api.ammannaidu.dev/auth/me \
  -b cookies.txt
```

---

## 📁 Project Structure

```
milo-dev/
├── client/                    # React frontend
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/           # Route components (Login, Home, etc.)
│   │   ├── lib/
│   │   │   ├── axios.js     # Axios instance with auth config
│   │   │   └── socket.js    # Socket.IO client setup
│   │   ├── store/           # Zustand state stores
│   │   └── main.jsx         # React entry point
│   ├── public/
│   └── dist/                # Production build output
│
├── server/                   # Node.js backend
│   ├── src/
│   │   ├── controllers/     # Business logic
│   │   ├── routes/          # Express route handlers
│   │   ├── models/          # Mongoose schemas
│   │   ├── middleware/      # Auth, validation, etc.
│   │   ├── lib/
│   │   │   ├── db.js       # MongoDB connection
│   │   │   ├── socket.js   # Socket.IO configuration
│   │   │   └── env.js      # Environment variable mapping
│   │   └── server.js        # Application entry point
│   └── uploads/             # Temporary file storage
│
└── README.md
```

### Key Files to Review

**Backend**
- `server/src/server.js` — Express setup, Socket.IO initialization, static serving
- `server/src/lib/socket.js` — WebSocket authentication and event handlers
- `server/src/controllers/auth.controller.js` — JWT generation and validation
- `server/src/controllers/message.controller.js` — Message CRUD operations

**Frontend**
- `client/src/lib/axios.js` — API client configuration with `withCredentials`
- `client/src/store/authStore.js` — Authentication state management
- `client/src/store/chatStore.js` — Message and user state
- `client/src/pages/HomePage.jsx` — Main chat interface

---

## 🎓 Technical Decisions & Tradeoffs

### Architecture Choices

**Monorepo Structure**
- ✅ Simplified development workflow, shared tooling, atomic commits
- ⚠️ Requires clear separation for split deployment

**JWT in HTTP-Only Cookies**
- ✅ Immune to XSS attacks, no manual token management in client code
- ✅ Automatic inclusion in requests, simpler client logic
- ⚠️ Requires CORS and `sameSite` configuration for production

**Socket.IO Over Native WebSockets**
- ✅ Automatic reconnection, fallback transports, room/namespace support
- ✅ Built-in event system, less boilerplate than raw WebSockets
- ⚠️ Requires persistent server (not serverless-friendly)

**Vercel (Frontend) + Render (Backend)**
- ✅ Frontend benefits from global CDN and edge caching
- ✅ Backend gets persistent connections for WebSockets
- ⚠️ Cross-origin cookies require careful configuration

---

## 🗺️ Roadmap & Improvements

### Immediate Next Steps
- [ ] Add `.env.example` files for easier onboarding
- [ ] Implement E2E tests (Playwright/Cypress)
- [ ] Set up GitHub Actions CI pipeline
- [ ] Add Docker Compose for local development

### Future Enhancements
- [ ] Message reactions and threads
- [ ] Group chat functionality
- [ ] Voice/video calling (WebRTC)
- [ ] Message search and filtering
- [ ] User blocking and reporting
- [ ] Rate limiting per user (enhanced Arcjet rules)
- [ ] Logging/monitoring (Sentry, Datadog)
- [ ] Redis for Socket.IO adapter (multi-server scaling)

---

## 🤝 Contributing

This is a portfolio project, but suggestions and feedback are welcome! Feel free to:
1. Open an issue for bugs or feature ideas
2. Fork and submit PRs for improvements
3. Star the repo if you find it helpful

---

## 📄 License

MIT License - Feel free to use this project for learning, portfolios, or as a starter template.

---

## 👤 Contact

**Ammannaidu**
- 📧 Email: ammannaidu.dev@gmail.com
- 💼 LinkedIn: [linkedin.com/in/ammannaidu](https://www.linkedin.com/in/ammannaidu-gollapalli-4591a639b/)
- 🐙 GitHub: [@Ammannaidu-228](https://github.com/Ammannaidu-228/milo-dev)
- 🌐 Live App: [milo.ammannaidu.dev](https://milo.ammannaidu.dev)

---

<div align="center">

**⭐ If this project helped you, consider giving it a star!**

Made with ❤️ using the MERN stack

</div>