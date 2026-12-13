# BloxHub

BloxHub is a browser-based prototype for discovering, creating, and sharing HTML5 games and websites.

## Features

- Publish an experience as public, visible to all friends, or visible to selected email addresses.
- Add registered users directly, or send and accept/decline friend requests.
- Browse suggested registered users and choose friends for a selected-audience upload.
- Upload HTML/JS files or start from built-in templates.

## Run locally

Open `index.html` in a modern browser. Accounts, friend lists, requests, and uploads are stored in that browser's `localStorage`; they are not synchronized between devices.

## Prototype privacy note

Visibility settings only filter the in-app gallery and player interface. They are not access control: locally stored game code can be inspected, and direct links or browser storage may expose restricted content. Do not upload confidential code or data. Real privacy requires a trusted backend that authenticates users and enforces authorization before serving content.
