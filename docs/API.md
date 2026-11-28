# Socket events

socket.io, websocket transport only. Wired in `server/socket.js`, room rules in `server/rooms.js`. Payloads that aren't objects are treated as `{}`. Event names the server doesn't know are ignored.

Events with an ack reply `{ error: 'CODE' }` on failure. Nothing here throws to the client.

## Client to server

| Event | Payload | Ack on success | Who |
|---|---|---|---|
| `room:create` | `{ nickname }` | `{ playerId, token, room }` | anyone not in a room |
| `room:join` | `{ code, nickname }` | `{ playerId, token, room }` | anyone not in a room |
| `room:rejoin` | `{ code, token }` | `{ playerId, token, room }` | holder of a token |
| `room:leave` | none | `{ ok: true }` | in a room |
| `option:add` | `{ name }` | `{ ok: true }` | any player, lobby only |
| `option:remove` | `{ optionId }` | `{ ok: true }` | host, lobby only |
| `team:pick` | `{ optionId }` (`null` = spectate) | `{ ok: true }` | any player, lobby only |
| `match:start` | none | `{ ok: true }` | host, lobby only |
| `match:input` | `{ seq, tick, move: {x, y}, aim, buttons }` | no ack | fighters |
| `net:ping` | none | `{}` | anyone (RTT probe) |

Notes:
- `token` is a secret per seat. The client keeps it so `room:rejoin` works after a dropped socket. A rejoin works while the room is locked, and a retried rejoin from the socket that already holds the seat just succeeds.
- Joining a second room, or creating or joining while already seated, gives `ALREADY_IN_ROOM`.
- A rejoin from a new socket kicks the old one (see `room:kicked`).
- `match:input` is validated by `validateInput` in `server/game/match.js`: `seq` and `tick` are non-negative integers, `|move| <= 1`, `aim` is a finite angle, `buttons` is a bitmask of `BUTTONS` (`shared/constants.js`). Invalid, stale (`seq` not increasing) or over-limit inputs are dropped silently.
- `match:start` drops options nobody picked and needs at least 2 populated teams.

## Server to client

| Event | Payload | When |
|---|---|---|
| `room:update` | public room (below) | Any change to the room |
| `match:snapshot` | `{ tick, acks, ring, suddenDeath, fighters, tickMs? }` | 20 Hz while a match runs. Volatile, so it can be dropped |
| `room:kicked` | `{ reason: 'REJOINED_ELSEWHERE' }` | The seat was taken by another socket. The old socket is disconnected |
| `server:restarting` | none | The server got SIGTERM, so all rooms are about to be lost |

Public room: `{ code, state, hostId, options: [{ id, name, color }], result, players: [{ id, nickname, teamId, connected }] }`.
- `state` is `lobby`, `match` or `results`. A finished room stays in `results` and locked.
- `result` is `null` until decided, then `{ optionId }` (`optionId` is `null` if nobody was left).

Snapshot: `acks` maps player id to the last input `seq` applied (for prediction replay). `fighters` entries carry position, velocity, knockback (`kx`, `ky`), `aim`, `hp`, `maxHp`, `alive`, `away` and the combat state `cs`. `tickMs` is `{ avg, max }` server tick time, about once a second.

## Error codes

| Code | Meaning |
|---|---|
| `BAD_NICKNAME` | Empty after cleaning (max 16 characters) |
| `NICKNAME_TAKEN` | Another player in the room has it (case-insensitive) |
| `ROOM_NOT_FOUND` | No such code (also when you aren't in a room) |
| `ROOM_LOCKED` | The match started or finished |
| `ROOM_FULL` | 10 players |
| `SERVER_FULL` | 300 rooms |
| `SERVER_RESTARTING` | The server is shutting down, so no new rooms |
| `BAD_TOKEN` | No seat in that room matches the token |
| `ALREADY_IN_ROOM` | This socket already holds a seat |
| `NOT_IN_ROOM` | The player has no seat in the room |
| `NOT_HOST` | Host-only action |
| `BAD_OPTION` | Empty after cleaning (max 20 characters) |
| `DUPLICATE_OPTION` | Same name already exists (case-insensitive) |
| `TOO_MANY_OPTIONS` | 10 options |
| `OPTION_NOT_FOUND` | Unknown option id |
| `NEED_TWO_TEAMS` | Fewer than 2 options have a player |
| `RATE_LIMITED` | Over 20 events per second per socket, or too many join/rejoin attempts per IP |
| `SERVER_ERROR` | A handler threw (logged on the server) |

The client adds `OFFLINE` and `TIMEOUT` (`public/js/connection.js`) when an emit can't be sent or gets no ack within 8 seconds. Their text lives in `public/js/ui/dom.js`.

## Limits and timing

All numbers are in `shared/constants.js` (`ROOM`, `NET`). A dropped socket keeps its seat for 60 s in the lobby and 20 s once the match starts. Join attempts are limited to 20 per minute per IP and rejoins to 60 per minute. Inputs are limited to 60 per second per socket.

## HTTP

`GET /health` returns `{ ok: true }`. Locally the server also serves `public/`, `shared/` and `/vendor` (the socket.io client).
