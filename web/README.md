# ArtFlow — Web

ArtFlow is an online marketplace for art: artists publish their works, clients buy them, bid on them in auctions and book art events.
This repo is the **web application** (Symfony). The same platform also has a [Java desktop app](https://github.com/hamhoum10/artflow-desktop) and a [mobile app](https://github.com/hamhoum10/artflow-mobile).

## Features

- **Articles (artworks)** with categories, ratings and favourites
- **Artists** and **clients**, with sign-up and login
- **Shopping cart**, orders, delivery and returns
- **Auctions** (enchères) on artworks
- **Events** with reservations and participants
- **Promo codes** and stock management
- **Chatbot** (BotMan) to help visitors
- QR codes, email notifications, pagination
- Admin back office (EasyAdmin)

## Tech stack

PHP 8 · Symfony 5.4 · Doctrine ORM · Twig · MySQL · BotMan · EasyAdmin · Docker Compose

## Run it

Needs PHP 8, Composer, the Symfony CLI and MySQL.

```bash
composer install
# set DATABASE_URL in .env.local, e.g. mysql://root:@127.0.0.1:3306/pi_dev
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
symfony serve
```

Open http://127.0.0.1:8000.
