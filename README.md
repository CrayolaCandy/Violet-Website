# Violet

A full-stack website for a Minecraft BedWars boosting service on PikaNetwork.

## Features
- Sign up, log in and log out
- Profile page with picture, player name and BedWars stats
- Stat, currency and bounty orders, which users can view and delete
- Player list with live BedWars stats

Messaging was started but is currently disabled.

## Built with
Node.js, Express, MySQL, HTML, CSS and JavaScript

## Running it locally
You need Node.js 20.6 or newer, MySQL, and a PikaNetwork API key (type `/apikey` in-game).

1. Create a MySQL database named `WebAccount` with these tables: `login`, `userProfile`, `admin`, `statOrder`, `currencyOrder`, `bountyOrder`, `chatTitle` and `chatMessage`. The setup script isn't included in this repo.
2. Create `Violet_Website/.env`:
   ```
   MYSQLHOST=localhost
   MYSQLUSER=root
   MYSQLPASSWORD=your_password
   MYSQLDATABASE=WebAccount
   MYSQLPORT=3306
   SESSION_SECRET=a_long_random_string
   PIKA_API_KEY=your_key
   ```
3. Install and start:
   ```
   cd Violet_Website
   npm install
   node --env-file=.env backend/mainExpress.cjs
   ```
4. Open http://localhost:3000

## Known limitations
This is a learning project for local use. Passwords are stored as plain text, so don't use real ones or host it publicly without fixing that first.
