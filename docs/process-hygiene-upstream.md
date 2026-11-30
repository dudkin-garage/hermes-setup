# Hermes process leaks: analysis and proposed upstream fixes

Status: proposal. Nothing in this repo launches the leaking processes, so the fixes below belong in
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) and
[browser-use/browser-harness](https://github.com/browser-use/browser-harness). A host-wide hourly reaper
and the agent-browser idle timeout are handled outside this repo.

## What leaked

On the Mac running the native Hermes install (`~/.hermes`, gateway under launchd via
`hermes gateway run --external-supervisor`), after about a month of uptime:

- 12 `python -m browser_harness.daemon` processes, 32–34 days old, all re-parented to launchd (PPID 1).
  Each had its own `BU_NAME`:
  - mostly random `sfr-<hex>` names,
  - one `fixture-red-tmp…` (a test fixture name),
  - a few task names (`lookupcell-release`, `dudes-crm-20261028`).

  Several had `HERMES_CRON_SESSION` set. So each session or cron run leaked one daemon.
- `node …/.hermes/cache/scratch/lookupcell-verification/server.mjs`, started by Hermes, ran for 34 days.

Together with leaks from other agents, these caused heavy swapping.

This repo's Docker deployment has the same code paths. In the container they are bounded by the
container's lifetime and its 4G memory limit. The image's `/init` entrypoint reaps zombies, but a live
orphan keeps running until the container restarts.

## Root cause 1: harness daemons are only stopped at process shutdown

Code references are against hermes-agent `bf0203a794`.

1. `browser_exec(code, session=…)` (`tools/browser_use_cli.py`) sets `BU_NAME=<session>` and runs the
   `browser-harness` CLI through `_run_cli_killing_process_group` (`start_new_session=True`). The CLI
   spawns `browser_harness.daemon`, one per `BU_NAME`. The daemon outlives the call by design, and its
   own session/process group means it survives its parent's death.
2. Each daemon is recorded in the module-level `_driven_daemons: dict[identity, home_key]`. That dict
   records the profile home but not the task/session that drove the daemon.
3. `stop_harness_daemons()` is called only from `cleanup_all_browsers()` (process shutdown,
   `/browser connect|disconnect`) and `cleanup_profile_browsers(home_key)` (profile switch).
4. At the end of a session, `run_agent` calls `cleanup_browser(task_id)`. That closes agent-browser
   sessions, CDP supervisors and cloud sessions for the task, but **not the harness daemons the task
   drove**. In a long-running gateway (cron jobs, Slack/Teams sessions) every distinct `session` name
   the model invents adds one daemon that lives until the gateway exits.
5. When the gateway does exit uncleanly (SIGKILL, launchd restart, crash, `hermes update` relaunch), the
   atexit path never runs. The daemons are in their own session, so they are re-parented to launchd and
   run forever. `browser_harness/daemon.py` (0.1.13) has no idle timeout and no parent-death check.

The `browser_exec` schema adds to this. It says *"Reuse the same name on every related call"*, but the
model still makes up a fresh name per run (`sfr-<hex>`), and nothing cleans that name up.

### Proposed fix (hermes-agent)

A. **Track daemons per task and stop them in `cleanup_browser(task_id)`.**

```python
# tools/browser_use_cli.py
_driven_daemons: dict[tuple[str, ...], tuple[str, str]] = {}  # identity -> (home_key, task_id)

# in browser_exec.dispatch():
_driven_daemons[daemon] = (hermes_home_key(), task_id or "default")

def stop_harness_daemons(home_key=None, task_id=None) -> None:
    with _driven_daemons_lock:
        daemons = sorted(k for k, (home, task) in _driven_daemons.items()
                         if home_key in (None, home) and task_id in (None, task))
        for k in daemons:
            _driven_daemons.pop(k, None)
    _reload_daemons(daemons)

# tools/browser_tool_lifecycle.py, end of cleanup_browser(task_id):
_best_effort("Browser Use harness daemon stop",
             lambda: stop_harness_daemons(task_id=task_id))
```

Today a daemon is keyed only by `BU_NAME` plus its dirs, so two tasks that reuse the same `session` name
share one daemon. With per-task stopping, the first task to finish stops the daemon the other is still
using. Either key the identity by task too (namespace `BU_NAME` as `<task-hash>-<session>`), or
reference-count the owners and stop the daemon when the last one finishes.

B. **Cap the number of daemons per gateway.** Keep an LRU of driven daemons (for example 4 per profile)
and `--reload` the least recently used one when a new name would go over the cap. This bounds the damage
even when a cleanup path is missed.

C. **Sweep orphans at startup.** When the gateway starts, find `browser_harness.daemon` processes whose
runtime dir is under this `HERMES_HOME` and whose PID-file owner is gone, then stop them. This is the
same identity check `_kill_verified_daemon` already does for agent-browser.

D. **Tool description.** For cron and one-shot runs, tell the model to omit `session` (use the shared
default daemon) unless it needs parallel isolation. Or have Hermes derive the session name from the
task id, so the model never invents one.

### Proposed fix (browser-harness)

The daemon should not depend on a well-behaved parent:

- **Idle TTL.** Exit after `BH_IDLE_TIMEOUT_S` (default for example 1800 s) with no IPC request, and
  remove the socket and PID file. Callers already respawn the daemon on demand, so this is safe.
- **Parent-death watch (opt-in).** If `BH_PARENT_PID` is set, poll `os.kill(pid, 0)` every 30 s, or use
  `kqueue` `NOTE_EXIT` on macOS and `prctl(PR_SET_PDEATHSIG)` on Linux, and shut down when that PID is
  gone. Hermes would pass the gateway PID.

```python
# browser_harness/daemon.py (sketch)
IDLE_S = float(os.environ.get("BH_IDLE_TIMEOUT_S", "1800"))
PARENT = int(os.environ.get("BH_PARENT_PID", "0") or 0)

async def _watchdog(self):
    while not self._stopping:
        await asyncio.sleep(30)
        idle = time.monotonic() - self._last_request
        parent_gone = PARENT and not _pid_alive(PARENT)
        if idle > IDLE_S or parent_gone:
            log(f"exiting: idle={idle:.0f}s parent_gone={bool(parent_gone)}")
            await self.shutdown()
```

## Root cause 2: scratch servers outlive the session

The Hermes terminal tool tracks background processes in `tools/process_registry.py`. When a session
closes, `kill_all(task_id)` stops them. It skips two kinds of process:

- processes started with `terminal(background=true, persist_on_release=true)`, which are skipped on
  lifecycle sweeps on purpose (#41225);
- processes that escaped the registry. `terminal_tool_guards.py` rejects `nohup`/`disown`/`setsid` in
  foreground commands, but `node server.mjs &` inside a script, or a child that daemonizes itself, is
  not tracked.

The `lookupcell-verification/server.mjs` server came from one of these two paths.

### Proposed fix (hermes-agent)

- Give `persist_on_release` a TTL (for example `persist_ttl_s`, default 24 h) after which a lifecycle
  sweep stops the process anyway. Also list persisted processes in `hermes status` / the dashboard so
  they're visible.
- When a process starts with its cwd or argv under `HERMES_HOME/cache/scratch/`, mark it as ephemeral.
  Never persist it, and stop it when the scratch dir's idle retention prunes that dir.
- When a session closes, also stop processes in the session's process group or systemd scope that are
  not in the registry. On macOS, where there is no scope, walk the descendants of the terminal's shell
  PIDs before the shell exits.

## Hermes-adapted process-hygiene rules

This repo ships no Hermes prompts or skills, because the Hermes home is mounted from the host. Paste
this into `~/.hermes/SOUL.md`, or into any skill that starts browsers or servers:

```markdown
## Process hygiene

Long-running processes you start (servers, watchers, browsers) must not outlive your task. Other agents
share this machine.

- Start servers/watchers only with `terminal(background=true)` so the process registry tracks them.
  Never use `nohup`, `&`/`disown`, `setsid`, `screen`/`tmux`, or `open -a`. Don't pass
  `persist_on_release=true` unless the user explicitly asked for the process to keep running.
- Before you finish, stop what you started (`process_manage(action="kill")`) and check that nothing is
  left: `lsof -nP -iTCP -sTCP:LISTEN` shows no port you opened. If the user wants something kept
  running, say so with its PID and port.
- `browser_exec`: use one `session` name per task and reuse it for every call, or omit `session` to use
  the shared default. Never invent a new name per step or per cron run. Each name starts a separate
  browser_harness daemon that does not exit on its own.
- agent-browser: one `--session <name>` per task, `agent-browser --session <name> close` when finished.
- Don't launch your own Chrome/Chromium with `--remote-debugging-port` / `--user-data-dir`.
- Prefer one-shot commands (`build`, `test --run`, `--watch=false`) and cap test workers
  (`--maxWorkers=2`).
```
