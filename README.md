<div align="center">

<img src="hero.png" alt="Pitchbook: live open slots on a turf pitch layout. See what's free. Book it in a minute." width="100%">

# Pitchbook

### See what's free. Book it in a minute.

Live slots and prices for turfs and indoor courts. One calendar for online, phone and WhatsApp bookings.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

**[Open the live site](https://pitchbook-turf.vercel.app)**

</div>

---

## The problem

Turfs, futsal grounds, badminton and padel courts, and gaming arenas are growing fast. Most small venues still take bookings by phone calls and WhatsApp messages, and run on notebooks and memory.

That causes four everyday pains:

| Pain | What happens |
|---|---|
| Endless calls and messages | Players ask for availability and prices every single time |
| Double bookings | The same slot is promised to two people |
| Scattered records | Bookings live in notebooks, chats and memory |
| No money picture | No view of revenue, busy hours or history |

Booking apps exist in big cities, but small independent venues are rarely served. Pitchbook is built for how these venues actually work today.

## What it does

| For | You can |
|---|---|
| **Players** | Browse facilities, see live open slots and prices, request a booking by date, start time and duration, track it, and cancel under the venue's policy |
| **Facility owners** | Run their own dashboard: approve or reject requests, add phone and WhatsApp bookings in seconds, edit prices, and see daily, weekly and monthly reports |
| **The admin** | Review venue applications and approve new owners |

Every booking, wherever it comes from, updates the same calendar. A slot cannot be booked twice.

## How a booking moves

```mermaid
flowchart LR
    A["View slots"] --> B["Request<br/>online, or owner enters<br/>a call or WhatsApp booking"]
    B --> C{"Conflict check<br/>in the database"}
    C -->|Slot taken| X["Rejected with a clear message"]
    C -->|Free| D["Owner approves<br/>or rejects"]
    D --> E["Calendar and<br/>reports update"]
```

## Two ways to sign up

| Choose | What happens |
|---|---|
| **Player** | Confirm your email, log in, and book straight away |
| **Facility owner** | Enter your venue name, phone, and how many football, cricket, badminton, padel, futsal and gaming spots you have. The admin approves the application, and your courts are created with starting prices you can edit |

Nobody can make themselves an owner by ticking a box. The role is only granted by approval.

## Security

Security lives in the database, not just the page.

- Passwords are hashed by Supabase Auth. Password reset works by email.
- **Row Level Security** on every table: players see only their own bookings, and each owner sees only their own venues, bookings and reports.
- Overlap checks, pricing, the 2-hour cancellation rule and owner approval run in database functions. The exclusion constraint blocks double bookings even if two people click at the same moment.
- Other players' names are never shown on the slot grid.
- Only the public (publishable) Supabase key is in the page. The secret key is never used or committed.
- A Content Security Policy, escaped output and security headers (see `vercel.json`).

## Built with

| Layer | Tech |
|---|---|
| Front end | HTML, CSS, JavaScript. A single page, no framework, no build step |
| Database and login | Supabase (PostgreSQL, Auth, Row Level Security, SQL functions) |
| Hosting | Vercel, deployed from GitHub |
| Design | Plain CSS with a light and dark theme, responsive down to phones |

## Project files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `vercel.json` | Security headers |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest` | Icons and install info |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `404.html` | Not found page |

## Run it locally

```bash
git clone https://github.com/abdullah-zeshan/pitchbook.git
cd pitchbook
npx serve .
```

It connects to the live Supabase project. To use your own, create a Supabase project, set up the tables (`profiles`, `facilities`, `bookings`, `owner_requests`), their policies and the booking functions, then replace the URL and publishable key at the top of the script in `index.html`. In Authentication, URL Configuration, set the Site URL and Redirect URLs to your own address.

## Know the limits

- This is a **first-semester ICT Lab prototype**, not a production system.
- There is **no online payment**. Players pay at the venue.
- Pricing is rule-based: an off-peak rate, and a peak rate from 6 to 11 PM.
- There is no native mobile app. The site works in any browser and can be installed to a phone.
- Booking times use Pakistan Standard Time.

## What could come next

WhatsApp and SMS reminders, Easypaisa and JazzCash payments, cancellation policy rules, customer reviews, multi-venue search, a waitlist, and loyalty offers. The next real step is talking to 5 to 10 turf owners to test the idea.

## Made by

**Abdullah Zeshan**
[GitHub](https://github.com/abdullah-zeshan)

<div align="center"><sub>ICT Lab Project, Computer Science, first semester.</sub></div>
