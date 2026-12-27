# ReqQuest

![Angular](https://img.shields.io/badge/Angular-23446c?style=flat-square) ![Analog](https://img.shields.io/badge/Analog-08776e?style=flat-square) ![Bun](https://img.shields.io/badge/Bun-75409a?style=flat-square)

An API workbench for REST requests, GraphQL queries and realtime connections. Reuse headers, environment variables and timeout settings across requests.

## Quick start

```sh
bun install --frozen-lockfile
bun run dev
```

Open [localhost:5173](http://localhost:5173). Use WebSocket for two-way messages or SSE for incoming events. Socket.IO and MQTT controls are placeholders. Avoid storing production tokens on shared devices.

Run `bun run test --run` for Vitest and `bun run build` for a production build.
