# Environment Variables

This document explains each environment variable in the `.env` file.

## Database

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string for the database | `postgres://user:password@localhost:5432/escapp` |

## Application Settings

| Variable | Description | Example |
|----------|-------------|---------|
| `APP_NAME` | The hostname of the application (without protocol) | `escapp.myserver.com` |
| `PORT` | The port on which the application will run | `3000` |
| `FULL_APP_NAME` | The full URL of the application including protocol | `https://escapp.myserver.com` |
| `LAST_MODIFIED_TERMS_OR_POLICY` | Date when terms of service or privacy policy were last modified. Users who accepted before this date will be prompted to accept again | `2025-03-12` |

## User Registration & Domains

| Variable | Description | Example |
|----------|-------------|---------|
| `WHITELIST_DOMAINS` | Comma-separated list of email domains allowed for student registration. If empty, all domains are allowed | `alumnos.upm.es,student.uef.fi` |
| `TEACHER_DOMAINS` | Comma-separated list of email domains that automatically identify users as teachers | `upm.es,uef.fi` |
| `DISABLE_CHOOSING_ROLE` | When `true`, users cannot choose their role during registration. Role is determined by email domain | `false` |
| `ENABLE_TEACHER_PERSONAL_INFO` | When `true`, teachers are are allowed to see the personal information of the participants in their escape rooms | `false` |
| `EMAIL_VALIDATION_STUDENT` | When `true`, students must verify their email address before accessing the platform | `true` |
| `EMAIL_VALIDATION_TEACHER` | When `true`, teachers must verify their email address before accessing the platform | `true` |

## Language & Export Settings

| Variable | Description | Example |
|----------|-------------|---------|
| `AVAILABLE_LANGUAGES` | Comma-separated list of languages available in the platform. Supported: `en` (English), `es` (Spanish), `sr` (Serbian) | `en,es,sr` |
| `EXPORT_ALLOWED` | Controls who can export escape rooms. Options: `ONLY_OWNER` (author/co-authors/admin), `ONLY_TEACHERS` (all teachers), `ONLY_USERS` (all logged-in users), `ALL` (everyone including guests) | `ONLY_OWNER` |

## Email Configuration

| Variable | Description | Example |
|----------|-------------|---------|
| `MAIL_PROVIDER` | Email provider type. Currently only `smtp` and Sendgrid are supported | `smtp` |
| `SMTP_HOST` | SMTP server hostname | `mail.smtp2go.com` |
| `SMTP_PORT` | SMTP server port. Common values: `587` (TLS), `465` (SSL), `25` (unencrypted) | `587` |
| `SMTP_SECURE` | Set to `true` only if using SSL on port 465. For TLS on port 587, use `false` | `false` |
| `SMTP_USER` | SMTP authentication username | `your-smtp-username` |
| `SMTP_PASS` | SMTP authentication password | `your-smtp-password` |
| `MAIL_FROM` | The "From" address for emails sent by the platform | `"Escapp <noreply@yourdomain.com>"` |

## Network

| Variable | Description | Example |
|----------|-------------|---------|
| `NETWORK_URLS` | JSON array of URLs for other Escapp instances in the network. Used for federated escape room sharing | `["http://localhost:3000", "http://localhost:3001"]` |

## Notes

- All boolean values should be `true` or `false` (lowercase)
- Domain lists are comma-separated without spaces
- The `NETWORK_URLS` variable must be a valid JSON array
- Most of these settings can be overridden from the admin panel under Environment Settings
