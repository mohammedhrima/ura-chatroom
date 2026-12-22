# chatroom

TCP chat: one server, many clients. Written in Ura on `@/core`.

<p align="center">
  <img src="assets/demo.gif" width="640" alt="server and client session">
</p>

```
  client ──┐
  client ──┼──▶  server Hub  ──▶  rooms / nicks
  client ──┘         │
                     ▼
                 Socket.poll
```

## Run

```
ura install
ura src/server.ura
./server &

ura src/client.ura
./client
```

Default port `6667`. Another port: `./server 7000`.

## Commands

| Command | Effect |
|---|---|
| `/nick name` | rename |
| `/join room` | switch room |
| `/dice` | roll |
| `/quit` | leave |

## Depends on

`@/core` · `@/cstd`

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
