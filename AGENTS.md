# AGENTS.md

## Cursor Cloud specific instructions

This is a Go TCP chat server (module `github.com/pranav-pandey0804/go-tcp-chat`). It has **zero external dependencies** — only Go standard library.

### Build & Run

- **Build**: `go build -o chat-server .`
- **Run**: `./chat-server` (listens on TCP port **8888**)
- **Lint**: `go vet ./...`
- There are no automated tests in this repository.

### Testing the server

Connect with any TCP client: `nc localhost 8888` (install `netcat-openbsd` if `nc` is not available).

Available commands: `/nick NAME`, `/join ROOM`, `/rooms`, `/msg TEXT`, `/quit`.

### Gotchas

- Port 8888 must be free before starting the server; if you get "bind: address already in use", find and stop the existing process.
- The `go-tcp-chat.exe` file in the repo root is a pre-built Windows binary — ignore it when developing on Linux.
