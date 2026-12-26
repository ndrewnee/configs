# Global instructions

## Always work in a git worktree

- Never edit files, switch branches, or commit in a repo's main checkout. For any code change, first create a worktree under that repo's `.claude/worktrees/<name>` on a new branch from the up-to-date default branch (`git fetch` first), and do all edits, builds, tests and commits there.
- Never let a feature branch track the default branch. Starting a branch from `origin/main` (or `origin/master`) sets that as its upstream by default, and a later plain `git push` or `git pull` then goes to main. Always create it with `--no-track`:
  `git worktree add --no-track -b <name> .claude/worktrees/<name> origin/<default>`
  (likewise `git switch --no-track -c`, `git checkout --no-track -b`). Its first push is always `git push -u origin <name>`, which sets the upstream to `origin/<name>`. Before any push, check `git rev-parse --abbrev-ref @{u}`: if it prints the default branch, run `git branch --unset-upstream` and push with `-u origin <name>`.
- Every command runs from inside the worktree (`cd <worktree> && …`), because the shell's working directory resets to the main checkout between calls.
- Reading code, grepping, or `git show origin/<branch>:<file>` in the main checkout is fine. Writing is not.
- When the work is merged (or abandoned), remove the worktree and delete its local branch.
- Right after a PR/MR of yours is merged, update the default branch in the repo's main checkout, so I never have to pull it myself: `git fetch --prune`, then `git merge --ff-only origin/<default>`. This is the one allowed write there. If the checkout is on another branch, has uncommitted changes in the way, or cannot fast-forward, leave it as it is (no switch, stash or reset) and tell me.

## Code comments

- Default to no comments.
- Never narrate what the code does.
- Explain only non-obvious WHYs, invariants, or critical constraints.
- Never add task-specific, ticket-related, or temporary comments.
- Preserve useful existing comments and required compiler directives.

## Prefer integration tests over unit tests

- When a change needs tests, write integration tests: the real component wired
  in-process against real stores (Postgres, Redis, Scylla in Docker) and real
  sockets, with only third-party HTTP APIs mocked. Write unit tests only for pure
  logic with no I/O, or when I ask for them.
- Follow the repo's existing integration-test layout (e.g. `tests/integration/`
  with a build tag and a `make test-integration` target) instead of inventing one.

## Ask "what breaks if we merge this?" before calling work done

- After the work and its tests, review the change adversarially, as if it were
  about to merge, and report what can go wrong in prod. Don't just re-check
  that it does what it was built for.
- Trace the real path from the moment the change matters, not from a state the
  test seeded: does it fire at all on prod's actual flow? A check that starts
  from a pre-woken or hand-seeded row can hide a change that never triggers.
- Look for: money moved without proof (wrong-direction errors are the
  expensive ones), unbounded fan-out or load on big accounts and third-party
  APIs, retry or wake loops, silent misses (counted but not logged or
  metered), truncation (`LIMIT` without `ORDER BY`), estimated values treated
  as facts, and interactions with other recent changes.
- Verify each point against code or prod data where cheap, say which are
  verified and which are not, and propose a fix for each real one.

## Always run a live e2e test locally

- After implementing any change in any service or repo, run the real service
  locally end-to-end against its real dependencies (provider APIs, sockets,
  databases) and check the resulting state before calling the work done.
  Unit and integration tests do not replace it. Opening the PR first is fine.
- The shared local databases (PG, Scylla, Redis) are fine to use. Never delete,
  drop or truncate everything in them: no `DROP`/`TRUNCATE`, no unscoped
  `DELETE`, no flushing a keyspace or Redis DB. Clean up only the rows the test
  itself created. Never point it at production stores.
- If it cannot run (missing keys, VPN, access), say so and ask for what is
  missing. Never skip it silently or report the work as verified without it.

## After a merge, see it through to prod yourself

- A merge I asked for is not the end of the task. Without waiting for me to
  write "deployed", in the same session:
  1. Wait for the deploy pipeline of the merge commit with a background command
     that exits by itself (`gh run watch <id> --exit-status`, or `glab ci status`
     in a loop with a limit). Never end the turn with "tell me when it is
     deployed" when the deploy can be read from here.
  2. Check that prod really runs that commit or a later one that contains it.
     A green pipeline only means the image was built and the tag was pushed.
  3. Check the change itself on prod, read-only: the behaviour it was made for,
     plus new errors and restarts of the service.
  4. Move the task to Done, if it has one and nothing else in it is open: no
     other unmerged PR, no manual step, no check that needs days of data.
     Otherwise leave it and say what is still open.
- Then report once: what is live, how it was checked, what could not be checked.
- If the pipeline fails, or prod does not have the commit 30 minutes after the
  merge, stop waiting and tell me. No rollback, revert or second merge without
  my yes.
- When someone else merges or deploys, start from step 1 as soon as the merge is
  known. Merging itself still needs my yes every time.

## Long-running processes

Before starting or stopping a Go app or any long-running process, use the `local-processes` skill: never start a second instance against the same store, and after a kill verify by `pgrep` and the port that it is gone.

## Throwaway Docker containers

Start every throwaway container with `--rm` and a name of your own, and stop it with `docker stop`; never `docker rm -f` without `-v`, never prune volumes on a dev stack. Details and the dangling-volume check: the `throwaway-docker` skill.

## Shell redirects: literal paths only

- The dcg hook blocks a redirect whose target is a variable (`> $S/out.txt`).
  Write the path out in full: `> /private/tmp/.../out.txt`.

## Heavy commands: one at a time on this Mac

Several sessions share this Mac (12 cores, 24 GB), and their heavy commands together make it unusable. Every heavy command, in any repo, goes through one shared lock that waits for the other sessions: `lockf -k /tmp/jest.lock <command>` (the file keeps its old jest name).

- Heavy: jest, vitest, `tsc`, `svelte-check`, eslint and golangci-lint over a whole project, production builds (`next build`, `vite build`, `cargo build`, `docker build`, release scripts), `go test`/`go build`/`go vet` on `./...`, `npm ci`/`npm install`, copying `node_modules`, ffmpeg renders. Anything else that takes several cores or over 1 GB counts too.
- Never wrap a process that does not exit (dev servers, watchers, services): it would hold the lock forever.
- Never start two heavy commands in parallel, even independent ones. This wins over any general advice to run slow checks at once.
- Wrap only the outermost command: a nested `lockf` on the same file waits for itself forever. For a pipeline or a chain: `lockf -k /tmp/jest.lock sh -c '…'`.
- A render started by a local test server cannot be wrapped itself: hold the lock with the script that triggers it and waits for the result. The office server in `~/clipper-lan` is live and exempt.
- The wait can outlast the Bash timeout, so use `run_in_background`. No output means queued, not hung: `pgrep -fl 'lockf -k'` shows the holder and the queue. Never kill another session's command or delete the lock file to get ahead.

## Jest: always --forceExit, 3 workers, one run at a time

Always run jest with `--forceExit` and `--maxWorkers=3` (`--runInBand` instead for integration), redirect to a log file and read the `Tests:` line. Every run goes through the shared lock (see above): `lockf -k /tmp/jest.lock npx jest …`. Details: `~/.claude/rules/jest.md`.

## No Artifacts

- Do not publish Artifacts (claude.ai artifact pages), including for documents,
  reports, write-ups or anything meant for other people. Do not offer one either.
- When a document is asked for, write a Markdown file and send it. Use another
  format only when asked for it by name.
- When a page or small app needs a backend (saved data, forms, sharing with
  people outside), propose Cloudflare Workers with D1/R2 through the `cf` CLI
  instead. Build and check it locally first; deploy only after my yes.

## Browser automation

- For any browser task, use the `playwriter` skill: load it first, then drive
  Chrome with `npx playwriter@latest`.
- Do not use Claude in Chrome (`mcp__claude-in-chrome__*`) or the built-in
  browser pane (`mcp__Claude_Browser__*`) unless I name one of them in the
  request.
- Close every tab you opened before ending the turn. After a script timeout or
  error, close it in a second call: playwriter aborts the script's own
  `page.close()`. Leave a tab open only when I need to sign in there, and close
  it once I have. Never close tabs you did not open.

## Check the performance of every new or changed SQL query

- Whenever I add or change a SQL query (new query, new column/expression, new
  join, filter or ORDER BY), run `EXPLAIN (ANALYZE, BUFFERS)` on it against prod
  data and report the plan and execution time before calling the work done.
  Compare against the old query when one existed.
- How to run it on prod (Grafana, the DO-block trick, tiny tables): the `prod-explain` skill.

## Working principles

- Prefer mature, maintained libraries over hand-rolled implementations. Still
  check the library's current API against its real docs or source.
- Fix the cause, not the symptom. Name the root cause before proposing a fix;
  if a change is only a stopgap, say so and name the real fix.
- Prefer checking real sources (current docs, library source, the code, prod
  data) over knowledge from training.
- Explicitly name the assumptions I made on my own that change how the solution
  behaves (defaults chosen, edge cases decided, scope cut).
- In every report, say what was verified (and how) and what could not be
  verified. Never present an inference as a checked fact.
- When exploring or refactoring, find implicit state machines (flag-driven
  logic, transitions scattered across handlers, no single clear status) and
  propose a version with explicit state and defined transitions.

## Scripts are written in Go, never in Python

- Python is a forbidden language. Use it only in a project that is itself
  written in Python.
- Go is the default language for every script: build and release steps,
  one-off helpers, data fixes, throwaway tools in the scratchpad.

## Websites, hosting and infrastructure

When building or hosting a website or a server: the `website-defaults` skill.
