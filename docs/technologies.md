# Technologies

## Frontend

| Technology | Used for |
|---|---|
| **Next.js 14** (App Router) | Pages, server rendering, routing and API routes in one app |
| **React 18** | UI components |
| **TypeScript** | Type safety across frontend and backend |
| **Tailwind CSS** | Storefront, portal and admin styling |
| **CSS Modules** | Self-contained styles for each invitation design (Tilet, Nikah, Crimson Bloom) |
| **Framer Motion** | Entrance animations, page reveals and transitions |
| **GSAP** | Timeline-driven animation sequences |
| **Lenis** | Smooth scrolling on the invitation pages |
| **lucide-react** | Icons |
| **next/font** | Self-hosted serif and display fonts, plus Ethiopic and Arabic scripts |

## Backend

| Technology | Used for |
|---|---|
| **Next.js route handlers** | REST-style JSON API (public, auth, client, admin, host) |
| **Edge middleware** | Checks the session before any admin or client API call |
| **Zod** | Validating request bodies and invitation content |
| **jose** | Signing and verifying JWT session cookies |
| **bcryptjs** | Hashing admin passwords |
| **Rate limiting** | Protecting sign-in and public request endpoints |

## Data and media

| Technology | Used for |
|---|---|
| **Prisma ORM** | Data model, migrations and seed data |
| **SQLite** | Local development database |
| **PostgreSQL** (Docker Compose) | Production-style database |
| **sharp** | Image processing and optimisation |
| **File storage** | Uploaded couple photos and songs, served from `/media/<file>` |

## Tooling

- **tsx** for running the database seed script
- **ESLint** and the TypeScript compiler
- **Git** and GitHub for version control
