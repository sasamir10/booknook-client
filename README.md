# BookNook

A shared online library where readers can discover books, contribute titles, borrow available copies, and return books when they are ready to pass them along. BookNook provides the frontend experience and authentication; book and borrowing records are managed by a separate Express API.

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Better Auth](https://img.shields.io/badge/Better_Auth-111827?style=for-the-badge)](https://www.better-auth.com/)

![BookNook Preview](public/booknook-preview.png)

**Live Preview:** [BookNook](https://yourbook-nook.vercel.app/)  
**Backend Repository:** [booknook-server](https://github.com/sasamir10/booknook-server)

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Data & Routing](#data--routing)
- [API Integration](#api-integration)
- [Testing](#testing)
- [Author](#author)

## Features

### Book Discovery & Browsing

- **Home Page:** Browse a rotating welcome banner, the six newest books, borrowing steps, and links to each collection category.
- **Search & Category Filters:** Search the collection by title or author and filter by Fiction, Science, History, Kids, or Others. Search and category selections are represented in the `/books` URL.
- **Book Details:** View a book’s description, category, contributor, copy counts, and date added on `/books/[id]`.
- **Availability:** Book cards and detail pages show whether copies are currently available.

### Accounts & Book Contributions

- **Email Authentication:** Create an account and sign in with email and password using Better Auth.
- **Google Sign-In:** Google OAuth is available when both Google client credentials are configured.
- **Add Books:** Signed-in readers can contribute a book with its title, author, category, description, copy count, and cover image.
- **Manage Contributions:** The My Books page lists the signed-in reader’s contributions and provides edit and delete actions. The interface explains that books with active loans cannot be deleted.
- **Cover Uploads:** Upload JPG, PNG, WebP, or GIF covers up to 5 MB. The authenticated upload route forwards images to ImgBB.

### Borrowing & Returns

- **Borrowing:** Signed-in readers can borrow a book when at least one copy is available and confirm the action in a dialog.
- **My Borrows:** View borrowed books with their borrow and return dates.
- **Returns:** Return a loan from My Borrows; the list updates after a successful response.

### Responsive Interface & Feedback

- **Responsive Design:** The interface adapts its navigation, forms, and book layouts for desktop, tablet, and mobile widths.
- **Loading & Error States:** Shared loading, empty, unavailable-service, error, and not-found views guide the user when data is pending or unavailable.
- **Notifications:** Sonner toasts provide feedback for authentication, uploads, book changes, borrowing, and returns.
- **Book Metadata:** The dynamic book detail route supplies a page title and description from the book record when it can be loaded.

## Tech Stack

- **Framework:** Next.js 16 (App Router, Server Components, Route Handlers)
- **Frontend:** React 19, TypeScript
- **Styling:** Tailwind CSS 4 and project-level CSS utilities
- **Authentication:** Better Auth with email/password, optional Google OAuth, and its JWT plugin
- **Authentication Database:** MongoDB with the Better Auth MongoDB adapter
- **Forms and Validation:** React Hook Form, Zod, and `@hookform/resolvers`
- **UI and Interaction:** Radix UI, Lucide React, Swiper, and Sonner
- **Backend:** Separate Express.js REST API for books and borrowing records
- **Cover Images:** ImgBB upload API; Unsplash imagery is used in the home-page slider
- **Development Tools:** Node.js, npm, TypeScript, ESLint, and Git

## Getting Started

### Prerequisites

- Node.js compatible with the installed Next.js 16 release
- npm
- MongoDB and a connection string for Better Auth data
- The BookNook backend API, running locally or deployed
- Google OAuth credentials to enable Google sign-in (optional in development)
- An ImgBB API key to enable book-cover uploads

### Installation

Clone the repository and navigate to the frontend project directory:

```bash
git clone https://github.com/sasamir10/booknook-client.git
cd booknook-client
```

Install dependencies:

```bash
npm install
```

Create the local environment file from the supplied example:

```powershell
Copy-Item .env.example .env.local
```

### Environment Variables

Configure the following values in `.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000
BETTER_AUTH_SECRET=replace-with-a-random-secret-at-least-32-characters
BETTER_AUTH_URL=http://localhost:3000
MONGODB_URI=mongodb://127.0.0.1:27017/booknook?replicaSet=rs0
DB_NAME=booknook
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
IMGBB_API_KEY=
```

**Environment variable notes:**

- `MONGODB_URI` and `DB_NAME` configure the MongoDB database used by Better Auth. The example URI uses a local MongoDB replica set.
- `BETTER_AUTH_SECRET` signs authentication data. It is required; production configuration requires at least 32 characters.
- `BETTER_AUTH_URL` is the client application origin. Development defaults to `http://localhost:3000`; production requires an HTTPS origin.
- `NEXT_PUBLIC_API_BASE_URL` points to the separate BookNook Express API. Development defaults to `http://localhost:4000`; production requires an HTTPS origin.
- `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` must be supplied together to enable Google sign-in locally. Both are required by the current production environment validation.
- `IMGBB_API_KEY` is used by the server-side upload route. Uploads return a configuration error if it is missing; production environment validation requires it.
- `MONGODB_DNS_SERVERS` is an optional, development-only, comma-separated list of resolver IP addresses for environments that need a DNS override.

For Google OAuth, configure the authorized redirect URI as:

```text
http://localhost:3000/api/auth/callback/google
```

Use the matching `/api/auth/callback/google` URL on the deployed client origin for production.

### Run Locally

Start the BookNook backend separately and make sure `NEXT_PUBLIC_API_BASE_URL` points to it. Then start the frontend:

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:3000
```

## Project Structure

```text
client/
├── public/
│   └── booknook-preview.png
├── scripts/
│   ├── run-tests.cjs             # Runs the TypeScript unit tests
│   └── test-preload.cjs          # Test-runner compatibility setup
├── src/
│   ├── app/                      # App Router pages, layouts, and route handlers
│   │   ├── api/
│   │   │   ├── auth/[...all]/    # Better Auth GET and POST handler
│   │   │   └── upload/           # Authenticated ImgBB cover upload
│   │   ├── books/[id]/           # Dynamic book detail page
│   │   ├── add-book/             # Protected contribution form
│   │   ├── books/                 # Public book collection
│   │   ├── login/                # Sign-in page
│   │   ├── my-books/             # Protected contributions page
│   │   ├── my-borrows/           # Protected borrowing page
│   │   ├── profile/              # Protected profile page
│   │   ├── register/             # Registration page
│   │   ├── globals.css           # Global styles
│   │   ├── layout.tsx            # Root layout and session-aware navigation
│   │   └── page.tsx               # Home page
│   ├── components/               # Shared UI and feature components
│   │   └── ui/                   # Radix-based dialog wrapper
│   ├── lib/                      # API, auth, validation, types, and utilities
│   └── instrumentation.ts        # Server environment initialization
├── .env.example                  # Environment variable template
├── next.config.ts                # Next.js image and environment configuration
├── package.json                 # Dependencies and development scripts
└── tsconfig.json                # TypeScript configuration
```

## Data & Routing

### Book and User Data

The frontend reads book and borrowing records from the separate BookNook API. It defines TypeScript interfaces for the data it consumes; the backend owns the book and borrowing storage and schema.

The frontend’s `Book` type includes:

- ID, title, author, category, cover image URL, and description
- Contributor name and total and available copy counts
- Creation and update timestamps

The `Borrow` type includes:

- Borrow and book IDs, book title, and book image
- User ID and email
- Borrow date and return date

Authentication data is managed separately by Better Auth through its MongoDB adapter, using `MONGODB_URI` and `DB_NAME`.

### Application Routes

| Route         | Description                                                            |
| ------------- | ---------------------------------------------------------------------- |
| `/`           | Home page with newest arrivals, category links, and borrowing overview |
| `/books`      | Book collection with search and category filters                       |
| `/books/[id]` | Book details and borrow confirmation; requires authentication          |
| `/add-book`   | Add a book to the collection; requires authentication                  |
| `/my-books`   | Manage the signed-in user’s contributed books; requires authentication |
| `/my-borrows` | View and return borrowed books; requires authentication                |
| `/profile`    | View the signed-in user’s account details; requires authentication     |
| `/login`      | Email/password or Google sign-in                                       |
| `/register`   | Create an account with email/password or Google                        |
| `/api/auth/*` | Better Auth authentication endpoints                                   |
| `/api/upload` | Authenticated book-cover upload endpoint                               |

Unknown routes use the custom not-found page. Book detail metadata is loaded dynamically when the backend responds with the requested book.

### Authentication

Authentication is handled by Better Auth. Its Next.js route handler is mounted at `/api/auth/*`, and authentication records are stored in MongoDB.

- Users can register and sign in with email and password; Google sign-in is available when configured.
- Protected pages call the server-side session helper and redirect signed-out users to `/login` with a callback URL.
- Callback URLs are restricted to paths on the BookNook origin.
- Email registration creates an account, signs out the new session, and sends the reader to the login page.
- Better Auth’s JWT plugin issues a 15-minute token containing the user ID, name, and email. The frontend attaches it as a bearer token to protected BookNook API requests.
- Sign-out is available from the responsive navigation menu.

### Book Discovery, Management & Borrowing

The home page and collection page fetch book data from the backend on the server. The collection page reads search and category values from its URL, restricts categories to the supported set, and requests newest-first results. Book details, personal contributions, and borrowing records are loaded through authenticated API requests.

Adding and editing use the same validated book form. A cover must be uploaded before the form can save; the returned image URL is included with the book fields in the backend request. The My Books page updates its local list after a successful edit or deletion.

Borrowing is initiated from a confirmation dialog on the book detail page. After the backend confirms the borrow, the page reloads the book data to refresh availability. My Borrows displays the loan dates and removes a returned item from the local list after the API confirms the return.

## API Integration

The frontend uses Next.js route handlers for Better Auth and cover uploads. Book and borrowing operations are sent to the separate Express API configured by `NEXT_PUBLIC_API_BASE_URL`. Authenticated backend requests include a Better Auth JWT in the `Authorization: Bearer <token>` header.

### Client Route Handlers

| Method        | Endpoint      | Purpose                                                                      |
| ------------- | ------------- | ---------------------------------------------------------------------------- |
| `GET`, `POST` | `/api/auth/*` | Better Auth sign-up, sign-in, sign-out, session, and related auth operations |
| `POST`        | `/api/upload` | Authenticate the user, validate a cover image, and forward it to ImgBB       |

### BookNook Backend API

The frontend calls the following backend endpoints:

| Method   | Endpoint                     | Purpose                                   |
| -------- | ---------------------------- | ----------------------------------------- |
| `GET`    | `/books?limit=6&sort=newest` | Load the home page’s newest arrivals      |
| `GET`    | `/books?...`                 | Load and filter the book collection       |
| `GET`    | `/books/:id`                 | Load a book’s details                     |
| `GET`    | `/books?mine=true`           | Load the signed-in reader’s contributions |
| `POST`   | `/books`                     | Add a book                                |
| `PATCH`  | `/books/:id`                 | Edit a book                               |
| `DELETE` | `/books/:id`                 | Delete a book                             |
| `GET`    | `/borrows`                   | Load the signed-in reader’s borrows       |
| `POST`   | `/borrows`                   | Borrow a book                             |
| `DELETE` | `/borrows/:id`               | Return a borrowed book                    |

### External Services

| Service              | Purpose                                                 |
| -------------------- | ------------------------------------------------------- |
| BookNook Express API | Book discovery, book management, borrowing, and returns |
| MongoDB              | Better Auth persistence through the MongoDB adapter     |
| ImgBB                | Hosts uploaded book-cover images                        |
| Unsplash             | Supplies the home-page hero imagery                     |

## Testing

Run the automated test suite:

```bash
npm test
```

Run ESLint:

```bash
npm run lint
```

Run the TypeScript check:

```bash
npm run typecheck
```

Create a production build and start it locally:

```bash
npm run build
npm start
```

The existing automated tests cover validation rules, safe callback URLs, book collection query handling, development DNS configuration, and server environment validation.

## Author

**Sabbir Ahmed Samir**

- GitHub: [@sasamir10](https://github.com/sasamir10)
- LinkedIn: [Sabbir Ahmed Samir](https://linkedin.com/in/sabbirahmed10)
