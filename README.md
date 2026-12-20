# FAIZAN FLY — Kite Fight Arena

A mobile-first playable kite battle game. The home screen is rendered and animated live on canvas (moving cloud layers, kites and tails, skyline, rooftop character, wind particles); no screenshot is used as gameplay.

## Run locally

```sh
npm install
npm run server   # separate terminal: room service on :3001
npm run dev      # Vite preview on :5173; proxies /ws to the room service
```

For two devices, expose both the Vite app and the room service behind the same HTTPS host/proxy. The included WebSocket room service creates unique six-digit private room codes, supports join/leave and four-player lobby capacity, and relays state messages. Progress and inventory currently save locally in the browser; this starter does not yet include secure account authentication, server-authoritative economy, production matchmaking, or a production 3D engine. Single-player kite duels, controls, match results, equipment collection/purchases, daily claim, profile, settings and local progression are playable.

# Petangudaungabe
