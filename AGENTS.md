# Agent instructions

This repo is the Docker/VPS deployment wrapper for Hermes (`containers/hermes/Dockerfile`,
`compose.yaml`, `Makefile` tunnels). See `README.md` and `docs/hermes-docker.md` for how it works.

## Process hygiene for agents

Long-running processes you start (dev servers, watchers, browsers, daemons) must not outlive your task.

- Start servers/watchers only through your harness's tracked background mechanism (Claude Code
  `run_in_background`, Codex background terminal, etc.). Never detach them with `nohup`, `&`/`disown`,
  `setsid`, `screen`/`tmux`, or `open -a`.
- Before you finish or hand back, stop everything you started and verify nothing is left: no listener on
  ports you opened (`lsof -nP -iTCP -sTCP:LISTEN`), no stray child processes. If the user explicitly wants
  something kept running, say so in your final message with its PID and port.
- agent-browser: use one session name per task/thread (e.g. the branch name) and reuse it for every step —
  never a new session per step. Run `agent-browser --session <name> close` when finished. Daemons also
  auto-exit when idle (`AGENT_BROWSER_IDLE_TIMEOUT_MS`), but don't rely on that.
- Don't launch your own Chrome/Chromium with `--remote-debugging-port` / `--user-data-dir`; use
  agent-browser. If you must, kill it before finishing.
- Prefer one-shot commands (`build`, `test --run`, `--watch=false`) over watch modes, and cap test workers
  (e.g. `--maxWorkers=2`) — other agents share this machine.

Repo-specific:

- `make tunnel*` targets run `ssh -N` in the foreground. Start them only as a tracked background task and
  stop them before you finish; never leave a tunnel holding ports 18642/19119.
- `docker compose up` for testing: use `-d` only if you run `docker compose down` before you finish
  (or the user asked for the stack to stay up — then say so). Don't leave one-off `docker run` containers
  behind; use `--rm`.

Hermes itself (the agent this repo deploys) has its own leak modes — browser_harness daemons and
persisted background processes. See `docs/process-hygiene-upstream.md` for the analysis, the proposed
upstream fixes, and a Hermes-adapted version of the rules above for `SOUL.md` / skills.
