<div align="center">

# 🎧 SoundWave

**A Spotify-style music streaming platform with a production-grade backend.**

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## ✨ Overview

SoundWave is a full-stack music streaming platform built to mirror how real SaaS products are engineered: custom authentication, direct-to-S3 uploads, Redis-backed caching and rate limiting, and a clean separation between API and client.

Instead of leaning on off-the-shelf auth or storage wrappers, every core piece was designed and built from scratch.

## 🚀 Features

### 🔐 Authentication & Security
- Custom **JWT authentication** with **refresh token rotation**
- **OTP verification** stored in Redis (never in the database) with automatic expiry
- Full **forgot / reset password** flow
- Refresh tokens hashed with **SHA-256** before storage
- User identity always derived from the **JWT payload**, never from the request body
- Subscription **plan embedded in the JWT** for fast plan-aware checks

### 🎵 Music
- **Direct-to-S3 track uploads** using presigned URLs, so files never pass through the API server
- **Paginated** track endpoints
- **Redis-cached** track responses for fast reads
- **Most-played** tracks endpoint

### 💎 Plans & Limits
- **Free-tier play limits** enforced with Redis TTL counters
- Plan-aware access control driven by the JWT

### 📧 Email
- Transactional emails with **Resend** and **React Email** templates

### 🖥️ Frontend
- **Next.js 14** app with middleware-based route protection
- **Axios instance with a refresh-token queue**, so concurrent requests wait for a single token refresh instead of racing
- **Zustand** for auth state
- **React Query** for server state, caching and data fetching

## 🏗️ Architecture

```
Client (Next.js 14)
   │  Axios + refresh-token queue
   ▼
API (Express.js)
   ├── PostgreSQL (Prisma)   → users, tracks, core data
   ├── Redis                 → OTPs, track cache, play-limit counters
   └── AWS S3                → track files via presigned URLs
```

## 🧠 Design Decisions

| Decision | Why |
|---|---|
| OTPs live only in Redis | Short-lived data shouldn't touch the database; TTL handles expiry automatically |
| SHA-256 for token hashing | Refresh tokens are high-entropy, so a fast hash is secure and avoids bcrypt's cost |
| `userId` from JWT, not request body | Prevents users from acting on behalf of others |
| Presigned S3 uploads | Large files bypass the API, saving bandwidth and server load |
| Refresh-token queue on the client | Parallel requests share one refresh call instead of triggering many |
| Plan inside the JWT | Plan checks need no extra database lookup |

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, Zustand, React Query, Axios |
| Backend | Node.js, Express.js |
| Database | PostgreSQL, Prisma ORM |
| Cache / Limits | Redis |
| Storage | AWS S3 |
| Email | Resend, React Email |
| DevOps | Docker, Docker Compose |

## ⚙️ Getting Started

### Prerequisites
- Node.js 18+
- Docker and Docker Compose
- An AWS S3 bucket
- A Resend API key

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/soundwave.git
cd soundwave

# 2. Start PostgreSQL and Redis
docker compose up -d

# 3. Install dependencies
npm install

# 4. Configure environment variables
cp .env.example .env

# 5. Run database migrations
npx prisma migrate dev

# 6. Start the development server
npm run dev
```

### Environment Variables

Configure these in your `.env` file:

- Database connection URL
- Redis connection URL
- JWT access and refresh secrets
- AWS credentials, region and S3 bucket name
- Resend API key

## 👤 Author

**Yash Patil**
Full-stack developer · Mumbai, India

[![GitHub](https://img.shields.io/badge/GitHub-yashsh13-181717?style=flat&logo=github)](https://github.com/yashsh13)

---

<div align="center">

If you found this project useful, consider giving it a ⭐

</div>
