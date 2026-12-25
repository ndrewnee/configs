---
name: local-processes
description: "Use before starting or stopping a Go app (go run, a built binary) or any other long-running local process: dev server, worker, watcher. Covers checking nothing is already running, running the built binary with a recorded PID, and stopping it with a verified kill."
---

# Running and stopping Go apps (and any long-running process)

`go run` compiles to a temp binary and starts it as a **child** process (e.g.
`/var/folders/.../go-build.../exe/watcher`). Killing the `go run` PID, the
wrapping shell, or a background Bash task does NOT reliably kill that child —
it keeps running, holding its port and writing to the database. A `pkill -f`
pattern that matches nothing also exits silently, which reads like success.

To run:
1. Before starting, check nothing of yours is already running:
   `pgrep -fl <binary-name>` and `lsof -nP -iTCP:<port> -sTCP:LISTEN`.
   Never start a second instance against the same database/store.
2. Prefer `go build -o <scratch-dir>/<name> ./cmd/<name>` and run the binary
   directly, so the PID you get is the app's own PID. Record it:
   `./<name> > app.log 2>&1 & echo $! > app.pid`.
3. If you must use `go run`, start it in its own process group
   (`set -m` / `setsid`) so the whole group can be killed together.

To stop:
1. Kill by the recorded PID (or `kill -- -<pgid>` for a `go run` group):
   `kill -INT <pid>`; graceful shutdown can hang, so after ~15 s use `-TERM`,
   then `-KILL`.
2. **Verify it is gone** before doing anything else:
   `pgrep -fl <binary-name>` shows nothing AND the port is free
   (`lsof -nP -iTCP:<port> -sTCP:LISTEN` is empty). Never trust the kill
   command's own (empty) output.
3. Only then start the next run.
