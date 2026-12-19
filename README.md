# Aura Invitations: Animated Digital Wedding Invitations

> Invitations your guests can't wait to open.

**Live demo:** [wedding-sooty-three.vercel.app](https://wedding-sooty-three.vercel.app/)

Aura Invitations is a full-stack web platform for **animated digital wedding invitations**. Every invitation opens with a cinematic entrance: a wax seal breaks, a palace gate swings open or a tilet scroll unrolls. After that, guests see the couple's story, music, schedule, venue directions, a live countdown and an RSVP form, all from one link on their phone.

Couples choose a design and send a request from the storefront, then follow it in a private client portal. The studio team builds, publishes and manages every invitation from an admin studio.

The designs are made for Ethiopian celebrations: Habesha kemis and tilet, Nikah gold and emerald, palace gardens and candlelit receptions. Invitations can be written in English, Amharic or both.

> **Note:** This is a showcase repository. The source code is private. This repo contains screenshots, architecture and documentation only.

---

## Screenshots

Want to see more? Open the [live site](https://wedding-sooty-three.vercel.app/) and try any design's entrance for yourself.

### Landing page
Animated phone previews of the invitation designs, with live RSVP and countdown cards.
![Landing page](assets/screenshots/home-hero.png)

### The collection: "Choose your entrance"
Pick a design to watch its entrance play, try the full invitation live, or request it for your own wedding.
![Design collection](assets/screenshots/design-collection.png)

### The guest experience
A live sample invitation (Zekarias & Rahel): countdown, schedule, venue and guest list.
![Guest experience](assets/screenshots/guest-experience.png)

### Every tradition, honoured
Five signature designs, from palace weddings to the coffee ceremony.
![Traditions](assets/screenshots/traditions.png)

---

## Architecture

![System architecture](assets/architecture/system-architecture.png)

One **Next.js 14** (App Router) application serves the storefront, the invitation pages, the client portal and the admin studio. API route handlers sit behind **edge middleware** that checks JWT session cookies. **Prisma** connects them to the database.
More detail: [docs/architecture.md](docs/architecture.md)

---

## Key features

- **5 signature designs**, each with its own animated entrance: The Sacred Garden, Lumina Royal Wedding, Crimson Bloom, **Tilet Scroll** and **Emerald Nikah**
- **Personalised guest links**: each guest's name appears on their envelope
- Live **countdown**, story, schedule timeline, venue and map, dress code, photo gallery and background music
- **RSVP** with attendance, number of guests and notes, plus a private **RSVP dashboard** for the couple
- **Client portal** with passwordless email sign-in and a **chat** with the studio for each request
- **Admin studio** with a 4-step **invitation builder**: choose a design, fill in the details, set the link and client, then review and publish
- Pause, resume, edit, duplicate or delete live invitations; photo and music uploads
- Mobile-first, with lighter media for visitors on slow connections

Full list: [docs/features.md](docs/features.md)

---

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| Animation | Framer Motion, GSAP, Lenis smooth scrolling, CSS Modules |
| Backend | Next.js route handlers, edge middleware, Zod validation |
| Auth | JWT session cookies (jose), bcrypt, one-time email sign-in links |
| Database | Prisma ORM, SQLite (development), PostgreSQL via Docker |
| Media | sharp image processing, uploaded photos and music |

More: [docs/technologies.md](docs/technologies.md)

---

## My role

**Full-stack developer** on a 2-person team. I built the platform's back office: the **admin studio and invitation builder**, the **client portal**, client sign-in and **chat**, and the **RSVP workflows**. I also designed two of the five invitation designs (**Tilet Scroll** and **Emerald Nikah**) and redesigned the **storefront landing page** shown in the screenshots.
See [docs/my-contributions.md](docs/my-contributions.md).

---

## Author

**Sura Nega**
