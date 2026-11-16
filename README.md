# BookNook

BookNook is a web-based library management platform where readers can discover books, contribute titles to a shared collection, and borrow and return available books.

![BookNook application preview](public/booknook-preview.png)

**Live Preview:** [BookNook](https://yourbook-nook.vercel.app/)  
**Backend Repository:** [booknook-server](https://github.com/sasamir10/booknook-server)

---

## Features

- **Authentication:** Sign up and sign in with email and password using Better Auth; Google OAuth is also supported.
- **Book Discovery:** Browse the shared book collection and view individual book details.
- **Search and Filtering:** Find books by title and narrow the collection by category.
- **Book Contributions:** Add books to the library and manage books you have contributed.
- **Book Management:** Edit or remove your own book entries.
- **Borrowing:** Borrow available books and view your borrowing records.
- **Returns:** Track return dates and return borrowed books.
- **Book Cover Uploads:** Upload JPG, PNG, WebP, or GIF covers through the authenticated upload route and ImgBB.
- **Responsive Interface:** Browse and manage the library on desktop, tablet, and mobile screens.

## Tech Stack

| Area                       | Technologies                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| **Frontend Framework**     | Next.js 16 (App Router), React 19, TypeScript                                             |
| **Styling**                | Tailwind CSS 4                                                                            |
| **Authentication**         | Better Auth, Google OAuth, JWT plugin                                                     |
| **Authentication Storage** | MongoDB, MongoDB Adapter for Better Auth                                                  |
| **Forms and Validation**   | React Hook Form, Zod                                                                      |
| **UI and Interaction**     | Radix UI, Lucide React, Swiper, Sonner                                                    |
| **Backend Integration**    | Express.js REST API ([separate repository](https://github.com/sasamir10/booknook-server)) |
| **Image Hosting**          | ImgBB                                                                                     |
| **Package Manager**        | pnpm                                                                                      |
| **Deployment**             | Vercel                                                                                    |

## Getting Started

### Prerequisites

Make sure the following tools and services are available:

- **Node.js 20.9 or later**
- **pnpm**
- **Git**
- **MongoDB** - a connection string for the authentication database
- **BookNook backend API** - run the [server project](https://github.com/sasamir10/booknook-server) locally or use an available deployment

### Installation

Clone the client repository and install its dependencies:

```bash
git clone https://github.com/sasamir10/booknook-client.git
cd booknook-client
npm install
```

Create a local environment file from the supplied example:

```bash
cp .env.example .env.local
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env.local
```

Open `.env.local` and configure the values described below. Do not commit `.env.local` or any file containing credentials.

### Environment Variables

| Variable                   | Required                                 | Description                                                                                           |
| -------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `MONGODB_URI`              | Yes                                      | MongoDB connection string used by Better Auth.                                                        |
| `DB_NAME`                  | Yes                                      | MongoDB database name for authentication data.                                                        |
| `BETTER_AUTH_SECRET`       | Yes                                      | Secret used by Better Auth. Use at least 32 characters in production.                                 |
| `BETTER_AUTH_URL`          | Yes in production                        | Base URL of the client application. For local development, use `http://localhost:3000`.               |
| `NEXT_PUBLIC_API_BASE_URL` | Yes in production                        | Base URL of the BookNook Express API. The development default is `http://localhost:4000`.             |
| `GOOGLE_CLIENT_ID`         | Required in production; optional locally | Google OAuth client ID. Set it together with `GOOGLE_CLIENT_SECRET` to enable Google sign-in locally. |
| `GOOGLE_CLIENT_SECRET`     | Required in production; optional locally | Google OAuth client secret.                                                                           |
| `IMGBB_API_KEY`            | Required in production                   | ImgBB API key used by the server-side book-cover upload route.                                        |

For local development, the main URL values are normally:

```env
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000
```

The repository's `.env.example` contains a local MongoDB URI example. Update it to match your MongoDB setup. The optional `MONGODB_DNS_SERVERS` setting is only intended for development environments that need a DNS resolver override.

#### Google OAuth Callback

When enabling Google sign-in, add the following authorized redirect URI to your Google OAuth client:

```text
http://localhost:3000/api/auth/callback/google
```

For production, register the equivalent callback URL using your deployed client domain:

```text
https://YOUR_CLIENT_DOMAIN/api/auth/callback/google
```

Google OAuth credentials must be provided as a pair. The current production environment validation also requires both Google OAuth values and `IMGBB_API_KEY`.

### Run the Application

Start the BookNook backend separately, following the instructions in the [backend repository](https://github.com/sasamir10/booknook-server). Make sure `NEXT_PUBLIC_API_BASE_URL` points to that API.

Then start the client:

```bash
npm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

To create and run a production build locally:

```bash
npm build
npm start
```

## Project Structure

```text
booknook-client/
├── public/
│   └── preview.png
├── scripts/
│   └── run-tests.cjs             # Test runner
├── src/
│   ├── app/                      # Next.js App Router pages and route handlers
│   │   └── api/
│   │       ├── auth/             # Better Auth route handler
│   │       └── upload/           # Authenticated book-cover upload endpoint
│   └── lib/                      # Authentication, database, API and environment utilities
├── .env.example                  # Environment variable template
├── next.config.ts                # Next.js configuration
├── package.json
├── pnpm-lock.yaml
└── tsconfig.json
```

## API Overview

The client uses two kinds of server-side endpoints: Next.js route handlers hosted by the client application and REST endpoints provided by the separate Express backend.

### Client Route Handlers

| Method        | Endpoint      | Description                                                                                                                     |
| ------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `GET`, `POST` | `/api/auth/*` | Better Auth handlers for authentication and session-related operations.                                                         |
| `POST`        | `/api/upload` | Accepts an authenticated image upload and forwards the cover image to ImgBB. Supports JPG, PNG, WebP, and GIF files up to 5 MB. |

### Backend API Integration

Book data and borrowing operations are handled by the Express backend. The client sends requests to the base URL configured in `NEXT_PUBLIC_API_BASE_URL`. Protected requests include a JWT in the `Authorization: Bearer <token>` header.

For the backend's complete endpoint list, request/response formats, and server-side implementation, see the [BookNook Server Repository](https://github.com/sasamir10/booknook-server).

## Testing and Quality Checks

The client provides scripts for automated tests, linting, type checking, and production builds.

```bash
# Run the automated test suite
npm test

# Check code style and lint rules
npm lint

# Run TypeScript checks
npm typecheck

# Verify the production build
npm build
```

## Behind the Architecture

**Sabbir Ahmed Samir**

- **GitHub:** [@sasamir10](https://github.com/sasamir10)
- **LinkedIn:** [Sabbir Ahmed Samir](https://linkedin.com/in/sabbirahmed10)

---

<p align="center">
  <strong>BookNook - Discover. Borrow. Read.</strong>
</p>
