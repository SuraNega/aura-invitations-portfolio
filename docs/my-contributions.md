# My Contributions

**Role:** Full-stack developer (team of 2)
**Period:** December 2026

My work turned a set of invitation demos into a platform a studio can run: an admin studio, a client portal, sign-in and chat, and RSVP handling. I also added two new invitation designs and redesigned the storefront.

## Platform and backend

- Built the **admin and client portals**, with their **API routes** for invitations, templates, requests, clients, conversations and RSVPs
- **Authentication:** admin sign-in with bcrypt-hashed passwords, passwordless **email sign-in links** for clients, and signed **JWT session cookies** checked by edge middleware
- **Client chat:** a conversation for every invitation request, with unread counts for both sides
- **RSVP workflows:** guest replies saved per invitation, and a private host dashboard for the couple
- **Invitation lifecycle:** draft, publish, **pause and resume**, duplicate and delete
- **Media uploads:** couple photos and songs stored on the server and served from `/media/<file>`
- Extended the **Prisma data model** and seed data, and added a Docker Compose PostgreSQL setup

## Admin studio and invitation builder

- Designed and built the **4-step invitation builder**: choose design, fill details, link and client, review and publish
- A **design-aware form** that shows only the fields the chosen design uses, with a checklist of what is still missing before publishing
- Link names suggested from the couple's names
- **Invitations list** and **requests inbox** views, plus shared admin UI components
- **Locked samples:** gallery demos can be copied but never edited

## Invitation designs

- **Tilet Scroll** (Ethiopian traditional): a tilet-bound scroll that unrolls as the entrance, the full invitation page with its motion and scroll animations, and RSVP
- **Emerald Nikah** (Muslim weddings): an emerald and gold arch entrance with Arabic design details, the full invitation page and its animations

## Storefront redesign

- Rebuilt the **landing page** shown in the screenshots: header, hero with animated phone previews, the "Choose your entrance" collection, the guest experience section, traditions and features
- Improved the **request this design** flow
- Added a **slow-connection mode** that serves lighter media on 2G/3G or when data saver is on
- Added self-hosted **fonts** and image optimisation settings
