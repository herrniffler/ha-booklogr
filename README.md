# BookLogr Home Assistant Add-ons

[BookLogr](https://github.com/Mozzo1000/booklogr) – self-hosted reading tracker (Reading / Already read / To be read / Did not finish, ratings, notes & reviews).

BookLogr runs as two containers, so this repository contains two add-ons:

| Add-on | Port | Image |
|---|---|---|
| BookLogr API | 5000 | `mozzo/booklogr` |
| BookLogr Web | 5150 | `mozzo/booklogr-web` |

## Installation

1. Add this repository: **Settings → Apps → App store → ⋮ → Repositories**
   `https://github.com/herrniffler/ha-booklogr`
2. Install **BookLogr API**, set `AUTH_SECRET_KEY` to a long random string (`openssl rand -hex 32`), start it.
3. Install **BookLogr Web**, set `BL_API_ENDPOINT` to the API URL as your browser reaches it (default `http://172.16.2.1:5000/`), start it.
4. Open `http://<HA-IP>:5150`, register your account.
5. Afterwards set `AUTH_ALLOW_REGISTRATION: "False"` (API) and `BL_ALLOW_REGISTRATION: "false"` (Web).

## Data

The SQLite database lives in `/data/books.db` of the API add-on and is part of HA backups.

## Reverse proxy

When publishing via Nginx Proxy Manager, the API must be reachable too; set `BL_API_ENDPOINT` to that public API URL.
