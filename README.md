# Pitchbook

Turf and indoor sports facility booking system. Players see live open slots and prices and request bookings online. Facility owners get their own dashboard for requests, phone and WhatsApp bookings, prices and reports.

ICT Lab project, Computer Science, first semester.

## Features
- Player sign-up, login, password reset by email
- Live slot availability and prices per facility
- Online booking requests with owner approval
- Owner sign-up with venue application (approved by the admin)
- Owner dashboard: today, requests, calendar, manual phone and WhatsApp bookings, prices, daily, weekly and monthly reports
- Double bookings blocked by the database itself

## Tech stack
- Front end: HTML, CSS, JavaScript (single page, no build step)
- Database and login: Supabase (PostgreSQL, Auth, Row Level Security)
- Hosting: Vercel, deployed from GitHub

## Security
- Passwords are hashed by Supabase Auth
- Row Level Security on every table: players see only their own bookings, owners see only their own venues
- Booking, price and cancellation rules run in database functions, not in the browser
- Only the public (publishable) Supabase key is used in the page. Never commit the `secret` or `service_role` key
- Content Security Policy and security headers (see `vercel.json`)

## Project files
| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `vercel.json` | Security headers |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest` | Icons and install info |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `404.html` | Not found page |

## Run locally
Open `index.html` in a browser. It connects to the live Supabase project.

## Set up your own Supabase project
1. Create a project at supabase.com.
2. Run the SQL for tables, policies and functions in the SQL Editor.
3. Put your Project URL and publishable key at the top of the script in `index.html`.
4. In Authentication, URL Configuration, set the Site URL and Redirect URLs to your deployed address.

## Deploy
Push to GitHub, import the repository in Vercel, and click Deploy. No settings needed.
