![Cloud Guard — Website](docs/cover.svg)

# Cloud Guard — Website

The public website for Cloud Guard, an encrypted cloud storage app with automatic photo and video backup.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

## Overview

**Cloud Guard** is a cloud storage application built around end-to-end AES-256
encryption, automatic photo and video backup, and unlimited free storage, with
Android as its target platform. This repository contains its static public
website: the landing page presenting the app ("Your files. Your control. Cloud
Guard."), product documentation, FAQ and legal pages, plus an admin page. It is
one part of a three-repository project — the Go backend and the admin application
live in their own repositories (see below).

## Key features

- Landing page (`index.html`) presenting the Cloud Guard project
- Documentation page (`docs.html`) and FAQ page (`faq.html`)
- Admin page (`admin.html`)
- Changelog (`changelog.html`), privacy policy (`privacy.html`) and terms (`terms.html`) pages, plus a custom `404.html`
- PWA-style `manifest.json`, `robots.txt` and `sitemap.xml` for installability and search indexing
- `setup.sql` database setup script and a small `build.js` build step
- `vercel.json` configuration for deployment on Vercel

## Related repositories

- Go backend: [Cloud-Guard-Go-Backend](https://github.com/shouvikofficial/Cloud-Guard-Go-Backend)
- Admin: [Cloud-Guard-Admin](https://github.com/shouvikofficial/Cloud-Guard-Admin)
- Website (this repo): [Cloud-Guard-Website](https://github.com/shouvikofficial/Cloud-Guard-Website)

## Tech stack

| Layer | Tools |
| --- | --- |
| Pages | HTML (`index.html`, `docs.html`, `faq.html`, `admin.html`, and more) |
| Styling | CSS (`css/`) |
| Behaviour | JavaScript (`js/`, `build.js`) |
| Assets | `assets/` |
| Database setup | SQL (`setup.sql`) |
| Deployment config | Vercel (`vercel.json`) |

## Project structure

```text
.
├── index.html       # Landing page
├── docs.html        # Documentation
├── faq.html         # Frequently asked questions
├── admin.html       # Admin page
├── changelog.html   # Changelog
├── privacy.html     # Privacy policy
├── terms.html       # Terms of service
├── 404.html         # Not-found page
├── css/             # Stylesheets
├── js/              # JavaScript
├── assets/          # Images and other assets
├── build.js         # Build script
├── setup.sql        # Database setup script
├── manifest.json    # Web app manifest
├── robots.txt
├── sitemap.xml
├── version.json
└── vercel.json      # Vercel deployment configuration
```

## Getting started

This is a static site — clone it and serve the folder with any static file server,
or open `index.html` directly in a browser:

```bash
git clone https://github.com/shouvikofficial/Cloud-Guard-Website.git
cd Cloud-Guard-Website
```

For deployment, the included `vercel.json` configures the site for Vercel. If you
need the database schema, see `setup.sql`; the backend services themselves live in
[Cloud-Guard-Go-Backend](https://github.com/shouvikofficial/Cloud-Guard-Go-Backend).

## Author

**Shouvik Dhali** — CSE graduate, research & development

- GitHub: https://github.com/shouvikofficial
- Portfolio: https://shouvikdhali.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mehshouvik420
