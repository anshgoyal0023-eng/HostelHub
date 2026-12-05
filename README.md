# HostelHub - Hostel Room Allotment System

A responsive web application for hostel room allotment, built with plain HTML5, CSS3 and JavaScript (ES6+).
Data is stored in the browser using the Web Storage API (`localStorage` for data, `sessionStorage` for the login session).
BCA Minor Project (BCA-508), Chaudhary Charan Singh University, Meerut - IMS Noida.

**Live demo:** [add your Vercel link here]

## Features
- Student registration and login (e-mail is case-insensitive)
- Search rooms by number, block (Boys/Girls) and bed capacity, with live vacancy
- Allot a room: 180-day validity, 1 active room per student, block must match the student's gender
- Vacate a room: automatic overstay charge of Rs. 50 per day after the due date
- Allotment history with dates and charges
- Warden pages: add rooms, view all allotments
- Route guards for logged-out users and role-based pages
- Responsive layout with light and dark themes

## Demo accounts
| Role | E-mail | Password |
|---|---|---|
| Student | akash@hostelhub.com | Hostel@123 |
| Warden | admin@hostelhub.com | Admin@123 |

## Run locally
No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000

## Deploy
1. Push this folder to a GitHub repository (main branch).
2. Import the repository on [Vercel](https://vercel.com) (no build command) or enable GitHub Pages.

## Project structure
```
index.html     # style, DB controller, views, router (single-page app)
vercel.json    # clean URLs
screenshots/   # UI screenshots
```

## Business rules
| Rule | Value |
|---|---|
| Allotment period | 180 days |
| Rooms per student | 1 |
| Overstay charge | Rs. 50 / day |
| Rent shown | Rs. 3000 / month |

## Limitations
This is a client-side prototype: data lives only in the browser, and passwords are stored in plain text for demonstration. A production system needs a backend, a database and hashed passwords.

## Author
Akash Kumar - BCA 5th Sem (2024-2027), IMS Noida. Guide: Dr. Pankaj Agarwal.
