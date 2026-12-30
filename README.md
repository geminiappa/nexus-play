# Nexus Play

Gaming storefront and account platform built with Node.js, Express and Neon PostgreSQL.

## Features in this starter
- Account registration and login with bcrypt password hashing and JWT authentication
- Public game catalog and user library
- Profile lookup API and admin-only game creation API
- Neon PostgreSQL integration and Render health endpoint
- Responsive Russian-language storefront UI

## Run locally
1. Install Node.js 20+
2. Copy `.env.example` to `.env` and fill in `DATABASE_URL` and a strong `JWT_SECRET`
3. Run `npm install`
4. Run `npm start`
5. Open http://localhost:3000

## Deploy
The included `render.yaml` describes a Render web service. Set `DATABASE_URL` in the Render dashboard to the Neon connection string. Render generates `JWT_SECRET` automatically.

## Database
The Neon database must have the schema created for Nexus Play: users, games, library, wishlist, reviews, email_tokens and game_sessions.

## Important MVP limitations
- Email verification delivery is not wired to an email provider yet.
- Game binary uploads and persistent object storage are not implemented. Render's local filesystem is ephemeral; use object storage before distributing real game installers.
- A desktop Windows installer is not included in this web deployment.
