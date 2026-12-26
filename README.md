# Wordle

A Wordle clone with Italian words, playable solo or in multiplayer rooms.

> **Project status:** I made this game while I was at university. I probably won't maintain it anymore, so the code is here as is.

## Features

- **Wordle Experience**: the classic mode, with six attempts to guess the word.
- **PVP**: rooms for 2 to 6 players who all get the same word; the first to guess it wins.
- Discord login, required for both modes.

## Tech stack

- **Frontend**: Angular 17, PrimeNG
- **Backend**: Python, FastAPI, WebSocket
- **Database**: MySQL

## Running with Docker

You need Docker (with Docker Compose) and a Discord application.

### 1. Create the Discord application

In the [Discord Developer Portal](https://discord.com/developers/applications), create an application and add this redirect in the OAuth2 section:

```
http://localhost:8000/auth/discord/callback
```

### 2. Configure the backend

Create the file `backend/auth/env/.env`, replacing the values in `<...>`:

```env
DISCORD_CLIENT_ID=<client id>
DISCORD_CLIENT_SECRET=<client secret>
DISCORD_REDIRECT_URI=http://localhost:8000/auth/discord/callback
DISCORD_OAUTH_URL=https://discord.com/oauth2/authorize?client_id=<client id>&response_type=code&redirect_uri=http%3A%2F%2Flocalhost%3A8000%2Fauth%2Fdiscord%2Fcallback&scope=identify

JWT_SECRET=<long random string>

APPLICATION_HOST=localhost
APPLICATION_EXPOSED_PORT=3000
```

### 3. Start it

```bash
docker compose up --build
```

The game runs at <http://localhost:3000>, and the API docs are at <http://localhost:8000/docs>.

### Playing from other devices (optional)

To play from other devices on your network, replace `localhost` with your computer's IP address in the `.env` file, in the Discord redirect, and in both files in `frontend/wordui/src/environments/`. Then rebuild with the command above.

## Known limitations

- Games are kept in memory, so restarting the backend loses them.
- Login doesn't work for Discord accounts without an avatar.
- It is meant for local use: the database uses default passwords, and the `/token` debug endpoint issues tokens without authentication. Don't expose it to the internet as is.
