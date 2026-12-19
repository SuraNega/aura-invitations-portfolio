# Architecture

![System architecture](../assets/architecture/system-architecture.png)

Aura Invitations is one **Next.js 14** application with five areas:

| Route | Who uses it | What it is |
|---|---|---|
| `/` | Visitors | Storefront: the collection, guest experience and the "request this design" flow |
| `/e/[slug]` | Guests | The invitation itself, with the design's entrance, details and RSVP |
| `/portal` | Couples | Client portal: requests, status and chat with the studio |
| `/dashboard/[slug]` | Couples | Private RSVP list, opened with a secret link |
| `/admin` | Studio team | Admin studio and invitation builder |

API route handlers live under `/api`, grouped by who may call them: `public`, `auth`, `client`, `admin` and `host`. Edge middleware checks the signed session cookie before any `/api/admin` or `/api/client` request reaches a handler.

## Request flow: from request to published invitation

```mermaid
sequenceDiagram
    actor C as Couple
    participant S as Storefront / Portal
    participant API as API routes
    participant DB as Database
    actor A as Admin

    C->>S: Pick a design, "Request this design"
    S->>API: POST /api/public/requests (brief)
    API->>DB: Save client, request and conversation
    API-->>C: One-time sign-in link by email
    C->>S: Open portal, chat with the studio
    A->>API: Build invitation (choose, fill, link, review)
    API->>DB: Save draft, check required fields
    A->>API: Publish
    API->>DB: Status = published
    API-->>C: "Your invitation is live" in chat
```

## RSVP flow

```mermaid
sequenceDiagram
    actor G as Guest
    participant I as Invitation page
    participant API as API routes
    participant DB as Database
    actor C as Couple

    G->>I: Open /e/[slug]?guest=Name
    I->>API: Load published invitation
    G->>I: Watch the entrance, scroll, fill RSVP
    I->>API: POST RSVP
    API->>DB: Save reply
    C->>API: Open /dashboard/[slug] (secret link)
    API-->>C: List of replies
```

## Data model

```mermaid
erDiagram
    TEMPLATE ||--o{ INVITATION : "design of"
    TEMPLATE ||--o{ INVITATION_REQUEST : "requested as"
    CLIENT ||--o| CLIENT_USER : "signs in as"
    CLIENT ||--o{ INVITATION : owns
    CLIENT ||--o{ INVITATION_REQUEST : sends
    INVITATION_REQUEST ||--o| CONVERSATION : has
    CONVERSATION ||--o{ MESSAGE : contains
    ADMIN_USER ||--o{ INVITATION : creates
    ADMIN_USER ||--o{ MESSAGE : writes
    CLIENT_USER ||--o{ MESSAGE : writes
    INVITATION ||--o{ RSVP : receives
```

- **Template:** one per design, with its entrance type and default content
- **Invitation:** a couple's invitation (draft, published, paused or archived). Its content is stored as JSON, so each design can have its own fields.
- **InvitationRequest, Conversation and Message:** a couple's order and the chat about it
- **Rsvp:** one reply from a guest

## Security

- Admin passwords are hashed with **bcrypt**
- Clients sign in with **one-time email links**; only a hash of each token is stored, and it expires
- Sessions are **signed JWTs** in cookies, checked at the edge
- The RSVP dashboard uses a secret link token, stored only as a hash
- Sign-in and public request endpoints are **rate limited**, and all input is validated with **Zod**
