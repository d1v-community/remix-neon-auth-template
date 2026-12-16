# Environment Variables Guide

> **Provisioned by d1v.** This file documents the variables this template reads. d1v also injects
> PAI (`D1V_PAI_*`), storage (`STORAGE_*`), jobs (`D1V_JOBS_*`, `D1V_CRON_SECRET`), email (`RESEND_*`), database (`PG*`, `NEON_*`) and
> "Sign in with d1v" (`D1V_OAUTH_*`) variables. Each one is described in a `#` comment in `.env` and in the
> full reference: https://www.d1v.ai/docs/environment. Enable a missing service with
> `d1v project ensure <database|pay|pai|storage|email|d1v-login|jobs> --project-id <id>`.

This guide explains all environment variables used in the Remix + Neon Email Authentication Template.

## Table of Contents

- [Required Variables](#required-variables)
- [Optional Variables](#optional-variables)
- [How to Get Each Variable](#how-to-get-each-variable)
- [d1v Jobs Variables](#d1v-jobs-variables)
- [Security Best Practices](#security-best-practices)
- [Examples](#examples)

---

## Required Variables

These variables must be set for the application to function properly.

### `DATABASE_URL`

**Description**: PostgreSQL connection string for your Neon database.

**Format**:
```
postgresql://<user>:<password>@<hostname>:<port>/<database>?sslmode=require
```

**Example**:
```
postgresql://neondb_owner:password123@ep-example.us-east-1.aws.neon.tech/neondb?sslmode=require
```

**How to get**: See [Getting Your Database URL](#database-url)

**⚠️ Important**:
- Always use `?sslmode=require` for security
- Never expose this in client-side code
- Keep this secret and secure

---

### `JWT_SECRET`

**Description**: Secret key used to sign and verify JWT tokens.

**Requirements**:
- Minimum 32 characters
- Should be random and unpredictable
- Keep this secret and never commit to version control

**Example**:
```
your-super-secret-jwt-key-change-in-production-at-least-32-chars
```

**Best Practices**:
- Use a random string generator
- Different secret for each environment (dev, staging, prod)
- Rotate periodically for enhanced security

**How to generate**:
```bash
# Using OpenSSL
openssl rand -base64 32

# Using Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"

# Using pwgen
pwgen -s 32 1
```

---

## Optional Variables

These variables enhance functionality but have sensible defaults.

### `APP_URL`

**Description**: The full URL where your application is hosted.

**Default**: `http://localhost:5173`

**Examples**:
```
http://localhost:5173           # Development
https://your-app.vercel.app     # Production
https://yourdomain.com          # Custom domain
```

**Usage**:
- Generating absolute URLs in emails
- Redirecting after login/logout
- CORS configuration

**When to change**:
- ✅ Deploy to production
- ✅ Using a custom domain
- ⚠️ Never change during development unless using a different port

---

### `RESEND_API_KEY`

**Description**: API key for Resend email service.

**Default**: Not set (emails are logged to console)

**Example**:
```
re_1234567890abcdef1234567890abcdef
```

**How to get**: See [Getting Resend API Key](#resend-api-key)

**What happens if not set**:
- Verification codes are logged to server console
- Email sending is skipped
- Useful for local development

**When to set**:
- ✅ Production deployments
- ✅ Testing email functionality locally
- ✅ Any environment where users should receive emails

---

### `NODE_ENV`

**Description**: Node.js environment mode.

**Values**: `development`, `production`, `test`

**Default**: `development`

**Examples**:
```
development
production
test
```

**Effects**:
- **Development**: Enables detailed error messages, hot reloading
- **Production**: Optimizes performance, hides error details
- **Test**: Configures for running tests

**When to change**:
- Automatically set by hosting platforms
- Never manually set in production (platforms handle this)

---

### `LOG_LEVEL`

**Description**: Minimum log level to output.

**Default**: `info`

**Values**: `debug`, `info`, `warn`, `error`

**Example**:
```
info
```

**What each level logs**:
- `debug`: Detailed debugging information
- `info`: General information (default)
- `warn`: Warnings and errors
- `error`: Only errors

**When to change**:
- `debug`: When troubleshooting issues
- `error`: For minimal logging in production

---

### Storage Variables

These variables enable the optional `storage.d1v.ai` upload demo.

### `STORAGE_BASE_URL`

**Description**: Base URL of the storage provider.

**Example**:
```
https://storage.d1v.ai
```

### `STORAGE_API_KEY`

**Description**: Server-side storage API key for the current project.

**Example**:
```
sk_xxxxxxxxxxxxxxxxx
```

**Important**:
- Keep this on the server only
- If it is missing, upload APIs must return a clear configuration error

### `STORAGE_PUBLIC_BASE_URL`

**Description**: Optional public file prefix.

**Example**:
```
https://storage.d1v.ai/public/files
```

### `STORAGE_PROJECT_ID`

**Description**: Optional project identifier injected by the platform.

### `STORAGE_PROJECT_EMAIL`

**Description**: Optional project storage identity email.

### Docs

- Storage docs: `https://storage.d1v.ai/docs`

---

## How to Get Each Variable

### Database URL

#### From Neon Dashboard

1. Go to [neon.tech](https://neon.tech) and sign in
2. Select your project (or create a new one)
3. Click on **Settings** in the left sidebar
4. Click on **Connection String**
5. Copy the **Connection string** from the **URI** section
6. Add `?sslmode=require` at the end if not present

The URL will look like:
```
postgresql://neondb_owner:password@ep-example.us-east-1.aws.neon.tech/neondb
```

**Important Notes**:
- Keep this URL secret
- Don't share it with anyone
- Use the "read/write" connection string for your app
- The password is automatically generated by Neon

---

### Resend API Key

#### From Resend Dashboard

1. Go to [resend.com](https://resend.com) and sign in
2. Go to **API Keys** in the dashboard
3. Click **Create API Key**
4. Enter a name (e.g., "Remix App")
5. Select permissions:
   - ✅ Sending access
   - ✅ Domain access
6. Click **Add**
7. **⚠️ Copy the API key immediately** - you won't see it again!

The API key will look like:
```
re_1234567890abcdef1234567890abcdef
```

**Important Notes**:
- Only shown once - save it securely
- Start with `re_`
- Can be revoked from the dashboard if compromised

#### Email Domain Setup (Recommended)

For better deliverability, set up a custom domain:

1. In Resend dashboard, go to **Domains**
2. Click **Add Domain**
3. Enter your domain (e.g., `yourdomain.com`)
4. Follow DNS verification steps
5. Once verified, use this domain in your email template

---

## d1v Jobs Variables

Injected by `d1v project ensure jobs --project-id <id>`. Used by `app/services/jobs.server.ts`; see [JOBS.md](./JOBS.md).

| Variable | Example | Server only | Purpose |
|---|---|---|---|
| `D1V_JOBS_API_URL` | `https://jobs.d1v.ai/v1` | no | Jobs API base URL (this is the default) |
| `D1V_JOBS_TOKEN` | `jobs_live_…` | yes | Schedules, reschedules and cancels jobs. Live token: counts toward the quota and `path` targets the production URL |
| `D1V_JOBS_TEST_TOKEN` | `jobs_test_…` | yes | Test token, development and preview only: free, 1,000 deliveries a day, `path` targets the development URL |
| `D1V_CRON_SECRET` | `whsec_…` | yes | Verifies job and cron deliveries (`X-D1V-Signature` or `Authorization: Bearer`). Same value in development and production |

---

## Security Best Practices

### 1. Never Commit Secrets

**❌ Never do this**:
```env
# .env
DATABASE_URL=postgresql://...
JWT_SECRET=my-secret
```

**✅ Instead**:
```env
# .env
DATABASE_URL=${DATABASE_URL}
JWT_SECRET=${JWT_SECRET}
```

**And set them**:
- In your shell: `export DATABASE_URL=...`
- In `.env.local` (gitignored)
- In your hosting platform dashboard

---

### 2. Use Different Secrets per Environment

```env
# .env.development
JWT_SECRET=dev-secret-32-characters-min

# .env.production
JWT_SECRET=prod-secret-different-from-dev
```

---

### 3. Rotate Secrets Regularly

- Change `JWT_SECRET` every 3-6 months
- If compromised, change immediately
- Use a secret management service for large teams

---

### 4. Use Strong Secrets

**❌ Weak**:
```
secret
password123
abc123
```

**✅ Strong**:
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6
```

---

### 5. Enable SSL Mode

Always append `?sslmode=require` to your database URL:
```
DATABASE_URL=postgresql://user:pass@host/db?sslmode=require
```

---

### 6. Restrict Database Access

In Neon dashboard:
1. Go to Settings → Database
2. Enable "Require SSL"
3. Configure IP restrictions if needed
4. Use separate credentials for different apps

---

## Examples

### Development Environment

**.env**:
```env
DATABASE_URL=postgresql://neondb_owner:password@ep-dev.us-east-1.aws.neon.tech/neondb?sslmode=require
JWT_SECRET=dev-secret-min-32-chars-for-development
APP_URL=http://localhost:5173
LOG_LEVEL=debug
# RESEND_API_KEY not set - logs to console
```

---

### Production Environment

**.env**:
```env
DATABASE_URL=postgresql://neondb_owner:secure_password@ep-prod.us-east-1.aws.neon.tech/neondb?sslmode=require
JWT_SECRET=prod-secret-strong-random-32+chars-change-me
APP_URL=https://yourdomain.com
NODE_ENV=production
LOG_LEVEL=warn
RESEND_API_KEY=re_1234567890abcdef1234567890abcdef
```

---

### Testing Environment

**.env.test**:
```env
DATABASE_URL=postgresql://neondb_owner:password@ep-test.us-east-1.aws.neon.tech/testdb?sslmode=require
JWT_SECRET=test-secret-for-jest-unit-tests
APP_URL=http://localhost:3000
NODE_ENV=test
LOG_LEVEL=error
```

---

### Docker Compose

**docker-compose.yml**:
```yaml
services:
  app:
    build: .
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:pass@db:5432/db?sslmode=require
      - JWT_SECRET=${JWT_SECRET}
      - RESEND_API_KEY=${RESEND_API_KEY}
      - APP_URL=${APP_URL}
    env_file:
      - .env.production
```

---

## Setting Environment Variables

### Local Development

**Option 1: .env file** (gitignored)
```bash
cp .env.example .env
# Edit .env with your values
```

**Option 2: Shell export**
```bash
export DATABASE_URL="your-url"
export JWT_SECRET="your-secret"
npm run dev
```

---

### Vercel

**Via CLI**:
```bash
vercel env add DATABASE_URL
vercel env add JWT_SECRET
```

**Via Dashboard**:
1. Go to your project
2. Settings → Environment Variables
3. Add each variable

---

### Netlify

**Via Dashboard**:
1. Site Settings → Environment Variables
2. Add variable name and value
3. Save and redeploy

---

### Railway

**Via CLI**:
```bash
railway variables set DATABASE_URL=your-url
railway variables set JWT_SECRET=your-secret
```

**Via Dashboard**:
1. Go to your project
2. Variables tab
3. Add new variable

---

### Fly.io

**Via CLI**:
```bash
flyctl secrets set DATABASE_URL=your-url
flyctl secrets set JWT_SECRET=your-secret
```

---

## Troubleshooting

### "DATABASE_URL is required" Error

**Cause**: Environment variable not set

**Solution**:
1. Check `.env` file exists
2. Verify variable name is `DATABASE_URL`
3. Restart development server after adding

---

### "JWT_SECRET must be at least 32 characters"

**Cause**: Secret is too short

**Solution**:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
# Use this as JWT_SECRET
```

---

### "Cannot connect to database"

**Cause**:
- Wrong URL format
- Database paused (Neon pauses on inactivity)
- Network issues

**Solution**:
1. Verify URL is correct
2. Check Neon dashboard - database should be active
3. Test connection manually:
   ```bash
   psql "postgresql://user:pass@host/db?sslmode=require"
   ```

---

### "Email sending failed"

**Cause**:
- Invalid RESEND_API_KEY
- Domain not verified
- API key lacks permissions

**Solution**:
1. Verify API key in Resend dashboard
2. Check key starts with `re_`
3. Verify email domain (if using custom domain)
4. Check API key has "Sending access" permission

---

## Validation

The application validates environment variables at startup using Zod. If validation fails:

```
Error: Invalid environment variables:
{
  DATABASE_URL: ['Required'],
  JWT_SECRET: ['String must be at least 32 characters long']
}
```

Ensure all required variables are set with valid values.

---

## Next Steps

Now that you understand environment variables:

1. [Read the API Documentation](API.md)
2. [Deploy to Production](DEPLOYMENT.md)
3. [Customize the Template](../app/services/verification.server.ts)

---

**Need Help?** Open an issue on GitHub or check the [FAQ](FAQ.md)
