# Flickora

Flickora is a front-end portfolio project for collecting little moments: a camera with effects and filters, a short clip feed, chats with sample friends and a private photo vault.

**Live demo:** https://sabahatatta200.github.io/Flickora/

> Portfolio demo by Sabahat Atta. Not a real social network: there is no server, no real accounts and nothing you type leaves your browser.

## Demo login

- Email: `ayla@flickora.test` (or username `ayla.flick`)
- Password: `flick1234`

You can also create your own local demo account on the sign-up page. Do not use a real password.

## Features

- Capture page with live camera (HTTPS or localhost), photo/video upload and a sample photo
- Effects before capture and colour filters after capture
- Pulse: a short clip feed with favourites, follow, comments, share and search
- Inbox with conversations, reactions, typing indicator and photo sharing
- Daily Flows with sample friends
- Moments viewer with replies
- Vault with saved Flicks, an imported Gallery and a passcode Locker
- Nearby page with a drawn map and fictional pins (no GPS, no map service)
- People, Alerts, profile editing, light/dark appearance and data export

## Tech

HTML, CSS and vanilla JavaScript. All data is saved in `localStorage`. No build step and no external services.

## Run locally

Open `index.html`, or serve the folder (for example `python -m http.server`) and open `http://localhost:8000/`. The live camera needs HTTPS or localhost; upload and the sample photo work everywhere.

Built by Sabahat Atta.
