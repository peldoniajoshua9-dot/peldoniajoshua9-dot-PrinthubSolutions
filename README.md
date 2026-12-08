# PrintHub Solutions

PrintHub Solutions is a Vite + React + TypeScript storefront with an Express API, MongoDB persistence, email/password authentication, and Cloudinary-backed private file uploads.

## Stack

- Frontend: React, TypeScript, Vite
- Hosting: Vercel
- API: Express deployed as a Vercel serverless function (`api/[...path].ts`)
- Database: MongoDB Atlas
- Authentication: Email/password, bcrypt password hashes, signed HTTP-only session cookies
- File storage: Cloudinary authenticated assets

## Local development

1. Copy `.env.example` to `.env`.
2. Fill in the required MongoDB, session, and Cloudinary values.
3. Install dependencies with `npm install`.
4. Run `npm run dev`.

## Deploy to Vercel

See `DEPLOYMENT_CHECKLIST.md` for the full setup. Add every required environment variable to the Vercel project before deploying.

## Important production limitations

- Email address verification and self-service password reset are not implemented yet. Do not open public registration to real customers until email verification and account recovery are added.
- New registrations are always customers. Promote the first owner account to `admin` directly in MongoDB Atlas. Staff accounts must also be provisioned by an administrator in MongoDB; the public registration form cannot grant elevated roles.
- Payment collection is not integrated with a payment gateway. GCash/Maya/bank references require manual staff verification.
- Inventory and team collections start empty. Add real branch, inventory, and staff data before relying on those dashboards.
- Cloudinary credentials are required for file uploads. Files are uploaded as authenticated assets; staff access is mediated by an authenticated API route.

## Security notes

- Never commit `.env`.
- Never expose `MONGODB_URI`, `SESSION_SECRET`, or `CLOUDINARY_API_SECRET` in `VITE_` variables.
- Use HTTPS in production. Vercel's production deployment provides HTTPS and secure session cookies.
- Configure MongoDB Atlas network access and database-user permissions deliberately.
