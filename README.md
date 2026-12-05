# ArtFlow

ArtFlow is an online marketplace for art: artists publish their works, clients buy them, bid on them in auctions and book art events.

The platform has three apps, each in its own folder:

| Folder | App | Tech |
|--------|-----|------|
| [`web/`](web) | **Web app** — the main site and the API: artworks, categories, cart and orders, auctions, events and reservations, promo codes, ratings and favourites, chatbot, admin back office | PHP 8, Symfony 5.4, Doctrine, Twig, MySQL |
| [`desktop/`](desktop) | **Desktop app** — stock management for the artworks | Java, JDBC, MySQL, NetBeans |
| [`mobile/`](mobile) | **Mobile app** — browse, add and edit artworks, profile and statistics; talks to the web API | Java, Codename One |

## How they fit together

```
 mobile app ──HTTP──▶ web app (Symfony) ──▶ MySQL ◀── desktop app (JDBC)
```

- The **web app** is the core: it serves the website and the API.
- The **mobile app** calls the web app's API (`http://127.0.0.1:8000/` by default).
- The **desktop app** works directly on the MySQL database.

## Run it

Each folder has its own README with full setup steps:

- [Web app](web/README.md)
- [Desktop app](desktop/README.md)
- [Mobile app](mobile/README.md)

## History

This repository combines three earlier repositories — `artflow-web`, `artflow-desktop` and `artflow-mobile` — with their full commit history. The old repositories are archived (read-only); the team members' other branches are still available there.
