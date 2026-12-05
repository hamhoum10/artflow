# ArtFlow — Desktop

Java desktop app of **ArtFlow**, an online marketplace for art. This part covers **stock management** for the artworks, stored in a MySQL database.
The same platform also has a [web app](https://github.com/hamhoum10/artflow-web) and a [mobile app](https://github.com/hamhoum10/artflow-mobile).

## Features

- Add, list, update and delete stock entries (CRUD)
- Service layer behind an interface (`stockInterface` / `stockService`)
- Single shared database connection (`MyConnection`)

## Tech stack

Java · JDBC · MySQL · NetBeans / Ant

## Run it

1. Create a MySQL database named `artflow` on `localhost:3306` (connection settings are in `MyConnection.java`).
2. Open the project in NetBeans and run it, or build with Ant:

```bash
ant run
```
