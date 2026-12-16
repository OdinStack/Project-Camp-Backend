# Project Camp Backend

A RESTful backend API for collaborative project management built with **Node.js**, **Express 5**, and **MongoDB**.

- **Detailed Code & Architecture Documentation:** [DOCS.md](./DOCS.md)
- **Product Requirements Document:** [PRD.md](./PRD.md)

---

## Features

- **Authentication & Security:** User registration, email verification, JWT access/refresh token rotation (cookies & Bearer headers), password change, and forgot/reset password flows via Mailtrap.
- **Project Management:** Create, list (with member counts), view, update, and delete projects.
- **Team & Role Management:** Invite members by email and manage per-project roles (`admin`, `project_admin`, `member`).
- **Tasks, Subtasks & Notes (In Progress):** Data models for tasks (with Multer file attachments), subtasks, and project notes; see [DOCS.md](./DOCS.md#11-implementation-status--known-quirks) for current route/controller status.

## Tech Stack

- **Runtime & Framework:** Node.js (ESM), Express `^5.1.0`
- **Database:** MongoDB with Mongoose `^8.16.5`
- **Auth & Validation:** `jsonwebtoken`, `bcrypt`, `cookie-parser`, `express-validator`
- **Uploads & Email:** `multer`, `nodemailer`, `mailgen`

## Project Structure

```text
├── DOCS.md                # Detailed documentation on how the code works
├── PRD.md                 # Product requirements specification
├── package.json           # Dependencies and scripts
├── public/images/         # Static assets & uploaded attachments
└── src/
    ├── index.js           # Entry point (env, DB connection, server start)
    ├── app.js             # Express setup, middleware, and route mounting
    ├── db/                # MongoDB connection
    ├── models/            # Mongoose schemas (User, Project, ProjectMember, Task, Subtask, ProjectNote)
    ├── routes/            # Healthcheck, Auth, and Project routers
    ├── controllers/       # Route handlers
    ├── middlewares/       # JWT auth, RBAC, Multer uploads, validation error handler
    ├── validators/        # express-validator request chains
    └── utils/             # ApiError, ApiResponse, asyncHandler, constants, mail helper
```

## Getting Started

### Prerequisites

- Node.js (v18+)
- MongoDB (local or Atlas)
- Mailtrap SMTP credentials (for verification & password reset emails)

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
PORT=3000
CORS_ORIGIN=http://localhost:5173
SERVER_URL=http://localhost:3000

MONGO_URI=mongodb://127.0.0.1:27017/project-management

ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d

MAILTRAP_SMTP_HOST=sandbox.smtp.mailtrap.io
MAILTRAP_SMTP_PORT=2525
MAILTRAP_SMTP_USER=your_mailtrap_user
MAILTRAP_SMTP_PASS=your_mailtrap_password

FORGOT_PASSWORD_REDIRECT_URL=http://localhost:5173/reset-password
```

### Running the App

```bash
# Development (nodemon)
npm run dev

# Production
npm start
```

## API Overview

| Prefix | Router | Status |
| --- | --- | --- |
| `/api/v1/healthcheck` | `healthcheck.routes.js` | Mounted |
| `/api/v1/auth` | `auth.routes.js` | Mounted |
| `/api/v1/projects` | `project.routes.js` | Mounted |
| `/api/v1/tasks` | — | Planned in `PRD.md` (partial controller only) |
| `/api/v1/notes` | — | Planned in `PRD.md` (model only) |

For full endpoint details, internal workflows, schemas, and known codebase issues, see [DOCS.md](./DOCS.md).
