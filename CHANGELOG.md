# Changelog

## 0.7.2-sandbox — 2026-04-24

Initial carve from `tmux-browse` core `lib/docker_sandbox.py`.
Stands alone as an extension so Docker's runtime cost doesn't
weigh on operators who don't need it.

Targets `tmux-browse >= 0.7.1` (the first core that has the
extension loader substrate). The agent extension picks this up
at `tmux-browse-agent >= v0.7.2-agent`, where
`agent.core_api` stops re-exporting docker_sandbox and the
agent runner lazy-imports `from sandbox import Sandbox, SUPPORTED`
when a configured agent has `sandbox: docker`.

### Contents

- `Sandbox` class: owns one container, one tmux server inside it,
  one session at `/workspace`.
- `SUPPORTED` flag: True when the `docker` binary is reachable and
  responds to `docker info` at import time.
- `exec_tb(argv)` method: runs a `tb` command inside the sandbox
  against its one tmux session — same argv surface as the host tb.
- Idempotent `close()`; all-or-nothing `create()` (cleans up partial
  containers on failure).

### Tests

23 cases moved from core's `tests/test_docker_sandbox.py` covering
name sanitisation, mount validation, target-prefix boundary,
lifecycle, and the close-idempotence contract. Docker is stubbed
via `subprocess.run` mocks — the suite never touches a real Docker
daemon.
