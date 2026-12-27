# Combustion Cats

A real-time browser card game with rooms, served by Express and Socket.IO.

## Commands

Run from the root unless noted. These worked when this file was written, except where it says "not run" or "fails".

| What | Command | Notes |
|---|---|---|
| Install | `npm install --legacy-peer-deps` | Plain `npm install` fails; see below |
| Run | `npm start` | `http://localhost:3000`, or set `PORT` |
| Syntax check | `npm run build` | Only checks `server.js`. `lint` does the same |

## Where things are

| Path | What it is |
|---|---|
| `public/index.html` | The game people play: page, styles and script in one file of about 10,000 lines. Search it instead of reading it all |
| `server.js` | Rooms, rules and Socket.IO events |
| `src/` | A React version that is not served. Changing it does not change the game |

## Rules

- Plain `npm install`, which the README gives, stops with ERESOLVE because Vite 8 wants a newer `esbuild` than `package.json` allows.
- A rule change usually needs both `server.js` and `public/index.html`.
- There are no automated tests. Try a change with two browser sessions in one room.
- `.env.example` lists `GEMINI_API_KEY`, but no code reads it. The game runs without any keys.
- The version is in `package.json`, and the README links to that release. Change both together, and only for a release.
