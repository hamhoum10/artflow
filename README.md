# ArtFlow — Mobile

Mobile client of **ArtFlow**, an online marketplace for art. It talks to the [ArtFlow web back end](https://github.com/hamhoum10/artflow-web) through its API.
See also the [ArtFlow desktop app](https://github.com/hamhoum10/artflow-desktop).

## Features

- Walkthrough screens and login
- Browse articles (artworks) by category
- Add, edit and delete articles
- User profile
- Statistics screen
- Side menu navigation

## Tech stack

Java · [Codename One](https://www.codenameone.com/) (builds for Android, iOS and the simulator from one Java code base) · NetBeans / Ant

## Run it

1. Start the [ArtFlow web](https://github.com/hamhoum10/artflow-web) server on `http://127.0.0.1:8000` (the address is set in `src/utilities/Statics.java`).
2. Open the project in NetBeans (or IntelliJ) with the Codename One plugin.
3. Run it in the Codename One simulator, or use Codename One's build server to make an Android/iOS build.
