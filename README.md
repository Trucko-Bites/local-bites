# Local Bites

**Real-time food truck discovery on a live map.** Owners check in with one tap to drop a live pin at their current GPS location. Diners see who is open nearby, browse menus, get directions, and leave reviews.

Capstone group project, Code Platoon Cohort Juliett (2026).

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Django](https://img.shields.io/badge/Django-6.1-092E20?logo=django)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![PostGIS](https://img.shields.io/badge/PostgreSQL-PostGIS-336791?logo=postgresql)

<!-- TODO: add a live demo link and a screenshot or GIF of the map here -->

---

## Table of Contents

- [Why Local Bites](#why-local-bites)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [API Overview](#api-overview)
- [Running Tests](#running-tests)
- [Roadmap](#roadmap)
- [Team](#team)
- [Contributing](#contributing)
- [License](#license)

---

## Why Local Bites

Food trucks move every day, and their hours change with demand. Social media posts go stale within hours. Local Bites shows where a truck is parked right now and whether it is still open, because the owner sets that status from the truck and the map updates on its own.

---

## Features

### For Diners

- **Live map of nearby trucks.** The map centers on the diner's location and shows every truck within an adjustable search radius (up to 50 miles), sorted by distance.
- **Search any area.** A city or address search (for example, "Denver, CO") moves the map to that area.
- **Open/closed at a glance.** Open trucks are highlighted with their closing time. Closed trucks are grayed out. An "open only" filter hides closed trucks.
- **Truck profiles.** Selecting a truck on the map or in the sidebar opens its cover photo, cuisine, description, live status, average rating, and menu.
- **One-tap directions.** Opens Google Maps turn-by-turn navigation to the truck's exact parked coordinates.
- **Reviews.** A free customer account allows posting a 1–5 star rating, a comment, and a food photo (uploaded through Cloudinary). Each diner gets one review per truck and can edit or delete it at any time.
- **Automatic refresh.** The map refreshes every 30 seconds and pauses when the browser tab is in the background.

### For Truck Owners

- **One-tap check-in.** The owner logs in, picks a closing time, and taps **I'm here**. The phone's GPS location becomes the truck's pin, and the truck shows as open until that time.
- **Close early.** **Close now** takes the pin offline right away, for example when the truck sells out.
- **Automatic close.** If an owner forgets to check out, the truck closes on its own at the closing time they chose.

Owner accounts are created by an admin and linked to a truck in the Django admin. Self-registered accounts are customer accounts.

---

## Tech Stack

| Layer             | Technology                                                                                                              |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Frontend          | React 19, Vite, Material UI (MUI), Leaflet / React Leaflet                                                              |
| Backend           | Python, Django 6, Django REST Framework, GeoDjango, DRF-GIS (GeoJSON)                                                   |
| Database          | PostgreSQL with PostGIS (radius search on a GiST index)                                                                 |
| Auth              | Django session cookies with CSRF protection, same origin as the React app                                               |
| External services | OpenStreetMap tiles, OpenStreetMap Nominatim (place search), Cloudinary (review photos), Google Maps (directions links) |
| Infrastructure    | Docker Compose, Caddy (reverse proxy and automatic HTTPS), gunicorn, AWS EC2                                            |
| Tooling           | oxlint (frontend), Django test runner (backend)                                                                         |

---

## Architecture

```
Browser ──HTTPS──> Caddy (web container)
                    ├── /         -> built React app (static files)
                    ├── /api/*    -> Django + gunicorn (backend container)
                    └── /admin*   -> Django admin
                                       │
                                       └──> PostgreSQL + PostGIS (db container)
```

- **Radius search runs in the database.** PostGIS `dwithin` uses a spatial index, and results come back sorted by distance.
- **The browser tracks location.** `navigator.geolocation.watchPosition` re-queries the API as the diner moves.
- **One origin.** React calls `/api/...` on the same host (through Vite's proxy in development and Caddy in production), so no CORS setup is needed and no tokens are stored in the browser.

Full architecture notes, project layout, and the EC2 deployment guide are in [DEVELOPMENT.md](DEVELOPMENT.md).

---

## Getting Started

**Requirements:** Docker Desktop (running) with Compose v2, and git. Ports 5433, 8000, and 5173 must be free.

1. Clone the repository. These two lines can be pasted and run as one block:

   ```bash
   git clone https://github.com/Trucko-Bites/local-bites.git
   cd local-bites
   ```

2. Run the setup script (single command). It creates `.env` with generated secrets, builds and starts the containers, runs migrations, and loads sample trucks. It is safe to run again, because it never overwrites `.env` or existing data.

   Mac, Linux, Git Bash, or WSL:

   ```bash
   ./scripts/setup.sh
   ```

   Windows PowerShell:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\setup.ps1
   ```

3. Create an admin login (single command; it prompts for a username and password):

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

4. Open the app:
   - App: http://localhost:5173
   - Django admin: http://localhost:8000/admin/

Sample trucks are seeded around Redlands, Denver, Kansas City, New York, Chicago, Miami, and Seattle. Searching one of those cities jumps the map there.

---

## API Overview

All endpoints live under `/api/`. Truck responses are GeoJSON, and each truck's `geometry.coordinates` is `[longitude, latitude]`.

### Finding trucks

| Method | Endpoint              | Access | Description                                                                                                            |
| ------ | --------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------- |
| GET    | `/api/trucks/`        | Public | Paginated list of all trucks                                                                                           |
| GET    | `/api/trucks/nearby/` | Public | Trucks near a point, closest first. Query: `latitude`, `longitude`, `radius_miles` (max 50), optional `open_only=true` |
| GET    | `/api/trucks/<id>/`   | Public | Single truck detail                                                                                                    |
| GET    | `/api/places/search/` | Public | City or address lookup. Query: `query`                                                                                 |

### Reviews

| Method | Endpoint                                | Access        | Description                                                               |
| ------ | --------------------------------------- | ------------- | ------------------------------------------------------------------------- |
| GET    | `/api/trucks/<id>/reviews/`             | Public        | All reviews for a truck                                                   |
| POST   | `/api/trucks/<id>/reviews/`             | Logged in     | Create or update the user's review (owners cannot review their own truck) |
| PATCH  | `/api/trucks/<id>/reviews/<review_id>/` | Review author | Edit a review                                                             |
| DELETE | `/api/trucks/<id>/reviews/<review_id>/` | Review author | Delete a review                                                           |

### Truck owner operations

| Method | Endpoint                      | Access         | Description                                                                      |
| ------ | ----------------------------- | -------------- | -------------------------------------------------------------------------------- |
| GET    | `/api/trucks/mine/`           | Logged in      | Trucks the user can check in (staff see all)                                     |
| POST   | `/api/trucks/<id>/check-in/`  | Owner or staff | Go live. Body: `latitude`, `longitude`, `open_until` (ISO time, within 18 hours) |
| POST   | `/api/trucks/<id>/check-out/` | Owner or staff | Close now                                                                        |

### Accounts

| Method | Endpoint              | Description                                                |
| ------ | --------------------- | ---------------------------------------------------------- |
| GET    | `/api/auth/csrf/`     | Sets the CSRF cookie                                       |
| POST   | `/api/auth/register/` | Create a customer account and log in (rate limited per IP) |
| POST   | `/api/auth/login/`    | Log in                                                     |
| POST   | `/api/auth/logout/`   | Log out                                                    |
| GET    | `/api/auth/me/`       | Current user                                               |
| GET    | `/api/health/`        | Health check                                               |

Request bodies, status codes, and rate limits are documented in [DEVELOPMENT.md](DEVELOPMENT.md#api).

---

## Running Tests

Single command, with the containers running:

```bash
docker compose exec backend python manage.py test trucks
```

---

## Roadmap

- Owner-managed menus, including marking items sold out (menus currently show sample items by cuisine)
- Owner analytics: how many diners viewed a truck's card at each location, by day and time
- React Native mobile app

---

## Contributing

The branch, commit, and pull request workflow and folder ownership are described in [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

Released under the [MIT License](LICENSE). © 2026 Trucko Bites.
