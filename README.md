# NVRM / NEVERMMIND — Full-stack Admin Edition

## What this includes

- Public storefront at `/`
- Private admin dashboard at `/admin`
- Password-protected login
- Password stored as a bcrypt hash in SQLite
- JWT session token (8 hours)
- Add, edit and delete products
- Product image upload (stored as image data in the SQLite database)
- Products added in Admin automatically appear on the storefront
- WhatsApp cart ordering
- Responsive design

## Admin login

Default credentials:
- Username: `Rayyan`
- Password: `Rayyan408354`

**For a live site, change these credentials in `.env` before deploying.**

## Run on your computer

1. Install Node.js 18+.
2. Open this project folder in Terminal.
3. Run:

```bash
npm install
npm run dev
```

4. Open the URL shown by Vite, normally `http://localhost:5173`.
5. Admin: `http://localhost:5173/admin`

## Production

The backend and frontend must be deployed together. GitHub stores the code; it does not itself run the Node.js server or database.

Set these environment variables on your hosting service:

```text
ADMIN_USERNAME=your-new-username
ADMIN_PASSWORD=your-new-password
JWT_SECRET=a-long-random-secret
PORT=4000
```

Do not commit `.env`.

## Important database note

This version uses SQLite. It is excellent for testing/small deployments, but some free cloud hosts have ephemeral disks. For a serious store, move the database to a managed PostgreSQL/Supabase database and store product images in object storage.

## WhatsApp

Change `WHATSAPP_NUMBER` near the top of `src/main.jsx` to your business WhatsApp number, including the country code and without `+`.
