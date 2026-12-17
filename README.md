# LAST PERSON STANDING — Firebase-connected iPad build

This package has been configured for the Firebase project `last-man-standing-4538e` and its Singapore Realtime Database.

## What is included
- `index.html` — the game
- `firebase.json` — Firebase Hosting configuration

## Before the game can run
The files are configured, but they are **not yet deployed**. The game needs to be published to Firebase Hosting (or another public HTTPS host) before the QR code can send players to it.

## Database access warning
The Realtime Database was created in Test mode. The rules shown in the Firebase console allow unauthenticated read/write access until January 16, 2027. This is acceptable only for a short, private demo with non-sensitive nicknames. Anyone who knows the database URL may read or alter game data. Do not use this configuration for a public or repeated event. After testing, secure the database with authentication and rules validated for this game's data model.

## Deploying
The Firebase project already has a Hosting site linked to the web app. Firebase's normal deployment flow uses the Firebase CLI (`firebase deploy --only hosting`), which requires a command-line environment. Safari on iPad does not provide that environment by itself.

A practical iPad-friendly route is to put these files in a GitHub repository and connect that repository to Firebase Hosting through the Hosting setup workflow, if the console offers the GitHub integration for this project. Otherwise, use a computer or a cloud development environment with the Firebase CLI.

Once deployment succeeds, open the Hosting URL on the iPad. The host creates a room and displays a QR code for players.

## Important
This is a demo build, not a production-secure game. Test with a few dummy players before using it at an office event. Keep the host iPad online during play.
