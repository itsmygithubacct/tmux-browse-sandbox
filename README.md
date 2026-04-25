# tmux-browse-sandbox

Docker-based execution sandbox for [tmux-browse](https://github.com/itsmygithubacct/tmux-browse).
Ships a small Python package that exposes a `Sandbox` class and a
`SUPPORTED` boolean, nothing more — the extension is a **library
contribution** with no HTTP routes, CLI verbs, or UI.

The only consumer today is
[tmux-browse-agent](https://github.com/itsmygithubacct/tmux-browse-agent):
when an agent is configured with `sandbox: docker`, the agent imports
`from sandbox import Sandbox, SUPPORTED` and runs the model's tool
calls against a containerised tmux server instead of the host's.

Lives in its own repo because Docker is a heavy (and optional)
dependency. Users who don't need it shouldn't carry the module —
leaving it in core would pull the whole contract into every fresh
clone.

## Install

Same mechanism as every other tmux-browse extension. From the
dashboard: **Config → Extensions → Sandbox module → Download
and enable**. From the shell:

```bash
cd tmux-browse
python3 -m lib.extensions install sandbox

# Or git-native, when manually adding to a checkout that doesn't
# yet have the catalog entry / submodule in .gitmodules
git submodule add https://github.com/itsmygithubacct/tmux-browse-sandbox.git extensions/sandbox
```

After install, the `extensions/sandbox/` directory is on `sys.path`
at server start, so any other extension can `import sandbox`.

## What's in here

- `sandbox/__init__.py` — the `Sandbox` class + `SUPPORTED`
  capability probe. Owns one container, one tmux server inside it,
  and one session at `/workspace`. All-or-nothing create + idempotent
  close; the `sandbox:` tmux-target prefix is the isolation
  boundary.

## Contract

The public surface is stable across the 0.x series:

```python
from sandbox import Sandbox, SUPPORTED

if SUPPORTED:
    sb = Sandbox(name="my-task", workspace="/path/to/repo")
    sb.create()                 # all-or-nothing
    try:
        sb.exec_tb(["ls"])      # run a tb command inside the sandbox
    finally:
        sb.close()              # idempotent
```

## Running the tests

Same two-checkouts layout as the agent extension:

```bash
git clone https://github.com/itsmygithubacct/tmux-browse.git ../core
PYTHONPATH=$(pwd)/../core:$(pwd) python3 -m unittest discover tests
```

Core's `.github/workflows/ci.yml` does the inverse — checks this
extension out and runs its tests alongside core's. Breakage on either
side surfaces on the other's PR.

## License

MIT, matches core.
