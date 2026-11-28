# Security, Authentication and Roles

Security is part of the architecture. Every new feature gets a security review.

## Contents
1. Authentication
2. Sessions and passwords
3. Admin panel route
4. Roles and permissions
5. Threat checklist
6. File uploads

## 1. Authentication

- **Email + password**: always available.
- **Phone + OTP**: only if an SMS API key/provider is configured. If not configured, do not show phone auth, OTP login or OTP registration, and do not show broken OTP UI. Availability is configuration-aware.

## 2. Sessions and passwords

- Admin and customer sessions/tokens expire after at most **7 days**.
- Never store plaintext passwords; use a strong password hash (argon2id or bcrypt with proper cost).
- Cookies: HttpOnly, Secure, SameSite. Session expiration enforced; token rotation where appropriate.
- Rate-limit login, registration and OTP endpoints.

## 3. Admin panel route

Do not use `/admin`. Generate a random 8-character route (for example `/x7Kd91Qa`) and store it securely (settings/config), not hard-coded. The random route is obscurity only: authentication and authorization are still mandatory on every admin route and API.

## 4. Roles and permissions

At minimum `ADMIN` and `CUSTOMER`. Optionally `EDITOR`, `AUTHOR`, `MODERATOR` when the project needs them. Use RBAC with extensible permissions. Check authorization server-side for every action.

## 5. Threat checklist

Protect against: SQL injection, XSS, CSRF, SSRF where relevant, authentication bypass, authorization bypass, broken access control, IDOR, rate-limit abuse, spam, malicious file uploads, MIME spoofing, oversized uploads, path traversal, credential exposure, secret leakage, privilege escalation.

Use: input validation (schema validation at API boundaries), output sanitization, authentication, authorization, RBAC, secure hashing, secure cookies, rate limiting, file validation, secret management.

## 6. File uploads

Validate by actual content (magic bytes), not just extension or client MIME. Enforce size limits, generate server-side filenames, block path traversal, store outside executable paths, never serve uploads in a way that executes them, restrict allowed types to what the CMS needs.
