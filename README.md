# Combustion Cats

The project version is in [package.json](package.json).

A real-time browser card game about keeping a hand of volatile cats under control. Players can create rooms, draw cards, and use coolant and action cards to stay in the match.

## Run locally

Use a current Node.js LTS release.

```sh
npm install
npm start
```

Open `http://localhost:3000`. Create a room and join it from a second browser session to try multiplayer. The Express server hosts the browser client and Socket.IO connection.

Run `npm run build` to check the server file for syntax errors.

The served game is in [public/index.html](public/index.html). Express serves that page and the Socket.IO endpoint from [server.js](server.js).
