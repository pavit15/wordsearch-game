# Word Race 2.0 — real-time multiplayer word search

A two-player online word-search game. Both players solve the same puzzle; each valid word can be claimed once, and the first valid claim earns the point. **There is no timer.** The round ends when every word has been found.

## Features
- Reconnection after refresh or a temporary network drop, using a per-room browser token.
- Shareable private room URLs (`https://your-site/?room=ABC123`) as well as six-character room codes.
- Six categories: Mixed, Space, Technology, Nature, Sports and Food.
- Three difficulty levels: Easy (10×10, 8 words), Medium (12×12, 12 words), Hard (15×15, 16 words).
- Rematch with the same two players and category/difficulty.
- Global leaderboard with wins, games played and total words found.
- Touch-friendly pointer-based selection for mobile and desktop.
- Server-side validation and scoring.

## Run locally
Install Node.js 18 or newer, then:

```bash
npm install
npm start
```

Open http://localhost:3000 in two browsers. Create a room, then share its invite URL or code.

## Deploy publicly with Render
1. Extract this ZIP and upload the contents to a GitHub repository.
2. In [Render](https://render.com), choose **New + → Web Service** and connect the repository.
3. Set **Build Command** to `npm install` and **Start Command** to `npm start`.
4. Deploy. Render supplies an HTTPS URL. Share that URL plus the room invite link with your opponent.
5. Both players can join from different devices and networks. Socket.IO uses the same HTTPS origin and upgrades to WebSocket automatically.

Railway is also supported: deploy the GitHub repository as a Node service, set `npm start`, and generate a public domain.

## Persistence and production notes
The leaderboard is stored in `data.json` on the server. On hosts with ephemeral filesystems, it may reset when the service restarts/redeploys. For persistent public stats on Render, attach a persistent disk and mount it at the app directory (or update `dbPath` to a mounted path). For a larger launch, move stats and room/session state to a managed database/Redis, add rate limiting and abuse controls, and configure backups.

Room state is held in server memory. Reconnection works while the server process and room remain alive; a server restart clears active rooms. The browser's saved token lets a player reclaim their seat after refresh/network loss, not after the server has lost the room.

## Project structure
```
word-race-v2/
├── server.js
├── package.json
├── README.md
└── public/
    ├── index.html
    ├── style.css
    └── app.js
```
