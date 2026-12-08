# Security Notes

- Passwords are hashed with bcrypt before storage. Password hashes are kept in the `authAccounts` collection, separate from profile records.
- Session tokens are signed with `SESSION_SECRET` and stored in an HTTP-only cookie. The cookie is Secure in production and expires after seven days.
- Login and registration endpoints are rate-limited.
- Public registration can only create customer accounts. Admin/staff roles must be assigned directly in MongoDB by the owner.
- Cloudinary upload signatures are generated server-side. Uploads are scoped to `printhub/<user-id>/` and stored as authenticated assets.
- Staff-only file access is provided through `/api/uploads/access`; the endpoint requires an authenticated staff/admin session.
- MongoDB is required for persistent operations. If it is unavailable, API requests fail rather than silently storing data in process memory.

Not yet implemented: email verification, password reset, and CSRF tokens beyond the SameSite cookie policy. These should be completed and tested before a public production launch.
