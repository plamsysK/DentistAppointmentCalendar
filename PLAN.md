# Dentist Appointment App: Plan

## Stack
- **Frontend:** React + Vite + TypeScript + FullCalendar.
- **Backend:** one C# Azure Functions app (.NET isolated) with HTTP API and timer jobs, using EF Core.
- **Database:** Azure SQL Database.
- **Login:** own email-code login with JWT tokens.

## Infrastructure
| Need | Service | Cost |
|---|---|---|
| Website | Static Web Apps **Free** | Free |
| API + timer jobs | One Function App, **Flex Consumption** | Free grant: 250k runs and 100k GB-s per month |
| Database | Azure SQL Database free tier | Free (100k vCore-seconds and 32 GB per month) |
| Function storage | Storage account (required by Functions) | cents |
| Email | Azure Communication Services Email | very low, pay per email |

**Estimated total: about $1–3 per month.** Covered by Visual Studio subscription credits.

## Phase 0: Setup
1. **Local tools:** .NET SDK, Node.js, Azure Functions Core Tools, SWA CLI, and the VS Code Azure extensions.
2. **Portal:** confirm the monthly credit and that the spending limit is on.
3. Create the resource group `rg-dentist-dev` in West Europe.
4. Add a budget alert at $10.
5. Create the Azure SQL Database. Choose the free offer with "auto-pause until next month".
6. Create the Function App (Flex Consumption, .NET isolated) and its storage account.
7. Create the Communication Services Email resource. Use the Azure-managed sender domain for dev.
8. Create the Static Web App (Free) and link it to the GitHub repo.
9. Put secrets in the Function App settings. Never put them in code.
10. Allow CORS on the Function App for the SWA domain only.

## Phase 1: MVP (login + calendar)
1. **Repo layout:** `/web` (React) and `/api` (C# Function App, with `Http/` and `Timers/` folders).
2. **EF Core models:** Clinics, Dentists, Rooms, Patients, Appointments, Users, Consents, LoginCodes, EmailConfirmations.

3. **Database wake-up handling** (the SQL free tier pauses after 15 minutes idle):
   - **Frontend:**
     - On app load, call `GET /api/health` at once to start waking the database.
     - Show a full-screen **animated tooth loader** with "Starting up, this can take up to a minute…".
     - Retry every 5 seconds, for up to **60 seconds**.
     - After 60 seconds, show a friendly error and a "Try again" button.
     - Use the same loader for any API call that is waiting on the database.
   - **Backend:**
     - `/api/health` runs `SELECT 1`.
     - EF Core `EnableRetryOnFailure` with a max delay of 10 seconds.
     - SQL connection timeout of 60 seconds.

4. **Registration** (name, email, phone):
   - **Validation**, on both frontend and backend:
     - **Name:** required, 2–100 characters.
     - **Email:** required, valid format, unique, stored in lowercase.
     - **Phone:** required. Validated with `libphonenumber-csharp` (default region BG) and stored in E.164 format, e.g. `+359888123456`.
   - **Data retention notice** (shown before the form can be submitted):
     - Contact and account data is kept for 2 years after the last visit.
     - Medical and dental records and treatment history are kept for at least 5 years, as required by Bulgarian law (Health Act and Ordinance No. 8 on medical documentation).
     - Because of this legal duty, those records can't be deleted on request, even under GDPR's "right to be forgotten".
   - **Required checkbox:** "I have read and agree to the data retention policy."
     - Unchecked by default; the form can't be submitted without it.
     - Saved in Consents: user, policy version, date and time, IP.
     - When the policy text changes, users see the notice again and must re-accept it at their next login.

5. **Email confirmation:**
   - After registering, the user gets an email with a confirmation link.
   - The link holds a random token, stored hashed, that expires in 24 hours and works only once.
   - The account can't book or log in until it's confirmed.
   - A "Resend confirmation" button, limited to 3 per hour.

6. **Login:**
   - The user enters their email and gets a 6-digit code by email.
   - The code is stored hashed, expires in 10 minutes and allows at most 5 tries.
   - Code requests are rate-limited per email and per IP.
   - On success, the API returns a signed JWT that expires in 8 hours.

7. **Roles:** patient (default), dentist, receptionist, admin.
   - The admin invites staff by email.
   - The API checks the role on every request.

8. **Calendar:**
   - Day and week views, per dentist or room, color-coded.
   - Create, edit and cancel appointments, with overlap checks.
   - Patient list and search.

## Phase 2: Patients and email
1. Public booking page that shows free slots. Logged-in patients only.
2. Email confirmation when an appointment is booked or cancelled.
3. **Timer job:** reminder emails sent daily, 24 hours before.
4. **Timer job:** recall emails for checkups every 6 or 12 months.

## Phase 3: Clinical
1. Teeth chart (SVG) and procedures per tooth.
2. Treatment plans.

## Phase 4: Invoices and mobile
1. Invoices, sent as PDF by email.
2. Make the app a PWA so it installs on phones.

## Data retention policy (from Phase 1)

### 1. Two data categories
| Category | Includes | Kept for |
|---|---|---|
| **Non-clinical** | Account, contact details, login data, reminder emails sent | 2 years after the last visit |
| **Clinical** | Medical/dental records, treatment history, teeth chart, treatment plans | **5 years** (legal minimum) after the last visit |

### 2. Settings
Periods are settings: `NonClinicalRetentionYears = 2` and `ClinicalRetentionYears = 5`.

### 3. Nightly timer job
- Deletes non-clinical data past 2 years.
- For clinical data past 5 years, it **flags it for admin review**. It never deletes automatically. The admin then archives it or deletes it.
- Deletes expired login codes, and unconfirmed accounts older than 7 days.

### 4. Delete requests
- **"Delete my data"** removes non-clinical data at once.
- Clinical data is kept and locked for 5 years. The user sees why.

### 5. Other GDPR features
- **Export my data**, as a JSON or PDF download.
- **Audit log:** who viewed or changed clinical records, and when.

## Later (not in scope yet)
- X-ray upload.

## Phase 5: Production
1. Move from Visual Studio credits (dev/test only) to a pay-as-you-go subscription.
2. Use an own email sender domain.
3. Have a lawyer review the retention periods and notice text.
4. Upgrade SQL from the free tier if the wake-up delay hurts users.
5. Add Application Insights, backups and a security review.
