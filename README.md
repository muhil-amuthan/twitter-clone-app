# Twitter Clone — Social Platform Backend

## 🔗 Project Links

- **Live Demo:** Not publicly deployed yet. Use the local setup instructions in this README.
- **Source Code:** [GitHub Repository](https://github.com/muhil-amuthan/twitter-clone-app)
- **Portfolio:** [Muhil Amuthan Portfolio](https://muhil-dev.vercel.app)

## 🔗 Project Links

- **Live Demo:** Not publicly deployed yet. Use the local setup instructions in this README.
- **Source Code:** [GitHub Repository](https://github.com/muhil-amuthan/twitter-clone-app)
- **Portfolio:** [Muhil Amuthan Portfolio](https://muhil-dev.vercel.app)

A Node.js and Express backend for a Twitter-style social application. It exposes API routes for user authentication, tweets, language preferences, OTP workflows, payments and subscriptions, with MongoDB persistence.

> **Who this is for:** Developers learning how a social application's backend is organized, or exploring REST APIs, MongoDB and subscription workflows.

## What this repository contains

- Express server and API route registration.
- MongoDB connection through Mongoose.
- User and tweet data models.
- Authentication routes.
- Tweet creation and retrieval routes.
- Like and repost interactions.
- Language, OTP, payment and subscription route modules.
- A scheduled subscription-expiry job.

## Technology

- Node.js (ES modules)
- Express
- MongoDB and Mongoose
- JSON Web Tokens
- Socket.IO
- Razorpay
- Nodemailer
- dotenv and CORS

## Getting started

### Prerequisites

- Node.js and npm
- A MongoDB database
- The environment credentials required by the backend

### Install

```bash
git clone https://github.com/muhil-amuthan/twitter-clone-app.git
cd twitter-clone-app/backend
npm install
```

Create a `.env` file in the `backend` directory. At minimum, the server requires:

```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
```

Add any additional authentication, email or payment credentials required by the route modules you intend to use. Keep real credentials out of Git.

### Run

```bash
npm start
```

The default port is `5001`. Check the server with:

- `GET /` — basic server status
- `GET /health` — health check

## Main API route groups

| Base path | Purpose |
|---|---|
| `/api/auth` | Authentication |
| `/api/tweet` | Tweet-related routes |
| `/api/language` | Language preferences |
| `/otp` | OTP workflows |
| `/api/payment` | Payment operations |
| `/api/subscription` | Subscription operations |

Additional user and post endpoints are registered in `backend/index.js`. Refer to the route files for request bodies, validation and response formats.

## Repository layout

```text
twitter-clone-app/
└── backend/
    ├── index.js
    ├── routes/
    ├── modals/
    └── utils/
```

## Security notes

- Never commit `.env` files or API secrets.
- Use strong, unique JWT and payment secrets.
- Review authorization and input validation before deploying publicly.
- Restrict CORS origins to the frontend domains you trust.
- Treat this repository as a development project until its security and deployment configuration have been reviewed.

## Author

**Muhil Amuthan M.**  
[GitHub](https://github.com/muhil-amuthan) · [LinkedIn](https://linkedin.com/in/muhil-amuthan-m)
