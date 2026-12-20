# Coordination

Repo specifics for parallel sessions. The general rules are in the
`marr-agents` skill; read it first.

## Areas

Every open issue carries exactly one area label.

| Label           | Covers                                                |
| --------------- | ----------------------------------------------------- |
| `area:backend`  | `server.py`, `api/*.py`                                |
| `area:frontend` | `public/` (HTML, CSS, JS, images)                      |
| `area:docs`     | `MANUAL_FOR_YOUR_AGENT.md`, `docs/adr/`                |

## Coordinator-owned files

Workers never edit these. Put the change, in full, in the hand-over comment
and the coordinator writes it on `main` after the merge.

- `README.md`
- `GLOSSARY.md`
- `AGENTS.md`
- `docs/agents/*`
- `docs/landing.png`
- `LICENSE`
- Release notes and known-issues files, when they exist

## Files most often shared

Check claim comments for these before starting:

- `server.py` (route table and endpoint mounting)
- `api/__init__.py`

## Live systems

None. iKnow is a local, loopback-only, read-only app with no deploy target.

## Checks

Run from the worktree root before handing over. Both must pass.

1. Compile:

   ```sh
   python3 -m py_compile server.py api/*.py
   ```

2. Smoke run: start the server, confirm the token link answers and a request
   without the token is refused.

   ```sh
   #!/usr/bin/env bash
   set -euo pipefail
   log=$(mktemp)
   port=$(python3 -c 'import socket;s=socket.socket();s.bind(("127.0.0.1",0));print(s.getsockname()[1])')
   python3 server.py --port "$port" >"$log" 2>&1 & pid=$!
   trap 'kill $pid' EXIT
   sleep 2
   url=$(grep -o "http://127.0.0.1:$port/?token=[^ ]*" "$log" | head -1)
   [ "$(curl -s -o /dev/null -w '%{http_code}' "$url")" = 303 ]
   [ "$(curl -s -o /dev/null -w '%{http_code}' "http://127.0.0.1:$port/")" = 401 ]
   echo smoke ok
   ```

   Never paste the token or the server's start-up output into an issue: it
   lists paths on the owner's Mac.

## Merging

Coordinator only. Squash-merge the worker's PR into `main` on
`virtualian/iKnow` (never upstream `8rank/iKnow`), then delete the remote
branch, remove the worktree and delete the local branch.

```sh
gh pr merge <n> --repo virtualian/iKnow --squash --delete-branch
git worktree remove <path> && git branch -D <branch>
```
