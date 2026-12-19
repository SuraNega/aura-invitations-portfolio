# Features

Aura Invitations has three kinds of users: **guests** who open an invitation, **couples (clients)** who order one, and **admins** who build and run the studio.

## For guests: the invitation

- **Cinematic entrance.** Every design opens with its own animated moment:
  - **The Sacred Garden:** a wax-sealed envelope opens in a botanical garden
  - **Lumina Royal Wedding:** an ornate palace gate swings open
  - **Crimson Bloom:** copper-gold light sweeps across a burgundy floral envelope before it opens
  - **Tilet Scroll:** a traditional Ethiopian tilet-bound scroll unrolls
  - **Emerald Nikah:** an emerald and gold arch for Muslim weddings
- **Personalised link:** the guest's name appears on the envelope (`/e/<couple>?guest=Sarah+and+David`)
- **Live countdown** to the wedding day (days, hours, minutes, seconds)
- **Our story:** chapters that appear as the guest scrolls
- **Order of events:** a timeline of the ceremony and reception
- **Venue and dress code:** address, a Google Maps link and colour swatches
- **Gallery** of the couple's photos
- **Background music** with a floating play/pause button
- **RSVP form:** attending or not, number of guests and notes, with a confetti celebration
- **English, Amharic or both**

## For couples: storefront and client portal

- **Storefront** showing the collection, with a live demo of every design
- **Request this design:** send a short brief (names, date, venue, wishes) from the storefront
- **Passwordless sign-in:** the couple gets a one-time sign-in link by email
- **Client portal:** see each request and its status (open, in progress, fulfilled)
- **Chat with the studio** about each request, with unread counts on both sides
- **Private RSVP dashboard:** a secret link that lists every guest's reply

## For the studio: admin panel

- **Secure admin sign-in** (password hashed with bcrypt, session stored in a signed cookie)
- **Invitation builder** in 4 steps:
  1. **Choose design:** start blank, from a sample, or from a client's request
  2. **Fill details:** the form shows only the fields the chosen design uses (names, date, schedule, venue, dress code, photos, music). A side panel lists what is still missing before it can be published.
  3. **Link and client:** the link name is suggested from the couple's names; pick an existing client or add one
  4. **Review and publish:** preview, then publish. The client is told in their chat.
- **Invitation list:** edit, **pause** (the link shows "Not available right now" and nothing is lost), resume, duplicate or delete
- **Requests inbox** and **conversations** with clients
- **Client** and **template** management
- **Uploads** for couple photos and songs
- **Locked samples:** the original demo invitations shown in the gallery can be copied but never edited

## Platform quality

- **Mobile-first** design: invitations are made to be opened on phones
- **Slow-connection mode:** lighter media for visitors on 2G/3G or with data saver on
- **Rate limiting** on sign-in, sign-in link and request endpoints
- **Validation** of all input with Zod
