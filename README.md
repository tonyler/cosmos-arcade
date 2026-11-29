# Cosmos Arcade

Browser PvP arcade games with ATOM wagers on Cosmos Hub, settled by a CosmWasm escrow contract.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![CosmWasm](https://img.shields.io/badge/CosmWasm-2E3148)
![CosmJS](https://img.shields.io/badge/CosmJS-2E3148)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Pick a game, put up some ATOM, and play a friend or a stranger for the pot. Funds are locked in an escrow contract on-chain, and the contract pays the winner when the match ends. Casual mode is free.

## Features

- **Pac-Man PvP:** two players, one maze, most dots in 90 seconds wins.
- **Void Arena:** 3D arena shooter in the browser (Three.js). First to 5 kills wins.
- **Keplr wallet:** connect, wager and get paid out without leaving the page.
- **On-chain escrow:** a CosmWasm contract holds both stakes and pays out the winner, minus fees.
- **Real-time matchmaking:** invite links or public matches, relayed over WebSockets.
- **Pluggable games:** add one entry to the game registry and matchmaking, escrow and settlement pick it up.

| Pac-Man PvP | Void Arena |
|---|---|
| ![Pac-Man PvP](docs/screenshots/pacgh.png) | ![Void Arena](docs/screenshots/voidgh.png) |

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Zustand |
| Games | Canvas and Three.js, no game engine |
| Server | Node.js, Express, ws, ioredis |
| Chain | Cosmos Hub, CosmWasm escrow contract in Rust, CosmJS |
| Wallet | Keplr |

## Getting started

Requirements: Node.js 20+, Redis, the Keplr browser extension.

```bash
git clone https://github.com/tonyler/cosmos-arcade.git
cd cosmos-arcade
cp .env.example .env

# frontend
cd frontend && npm install && npm run dev

# server (in a second terminal)
cd server && npm install && npm run dev
```

Or run everything with Docker:

```bash
cp .env.example .env
docker-compose up
```

## Configuration

Set these in `.env` (see `.env.example`):

| Variable | Used by |
|---|---|
| `VITE_CHAIN_ID`, `VITE_RPC_URL`, `VITE_WS_URL`, `VITE_ESCROW_ADDRESS` | Frontend |
| `PORT`, `REDIS_HOST`, `REDIS_PORT` | Server |
| `RPC_URL`, `SERVER_MNEMONIC` | Server wallet that reports results to the contract |

## How a match works

1. Connect Keplr and pick a game.
2. Choose casual (free) or competitive (locks ATOM in escrow).
3. Share the invite link or wait for a public match.
4. Both players ready up, the countdown runs, the game starts.
5. The server reports the winner on-chain and the contract pays out.

The server handles matchmaking and relays game state. Game logic runs in the browser.

## Adding a game

Add an entry to `frontend/src/lib/games.ts` with a slug, title, description, thumbnail and a lazy-loaded component. The full spec is in [`docs/plug_game.md`](docs/plug_game.md).

## Project structure

```
frontend/    React app and the games
server/      matchmaking, WebSocket relay, chain reporting
contracts/   CosmWasm escrow contract (Rust)
docs/        architecture, contract flow, game integration
```

## License

No license file yet. All rights reserved by the author.
