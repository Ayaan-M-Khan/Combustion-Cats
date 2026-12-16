# Combusting Cats

A real-time browser card game about keeping a hand of volatile cats under control. Players can create rooms, draw cards, and use coolant and action cards to stay in the match.

## Run locally

Use a current Node.js LTS release.

```sh
npm install
npm start
```

Open `http://localhost:3000`. Create a room and join it from a second browser session to try multiplayer. The Express server hosts the browser client and Socket.IO connection.

Run `npm run build` to check the server file for syntax errors.
