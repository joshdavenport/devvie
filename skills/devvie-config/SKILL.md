---
name: devvie-config
description: Create a project's devvie.toml, or check that an existing one is still current.
disable-model-invocation: true
---

devvie is a terminal app that starts and stops the dev servers of many projects. `devvie.toml`, in a project's root, tells it what that project runs and which ports each script takes. The aim is a file where every entry is backed by **evidence**: the line in the project that proves it.

## Steps

1. **Run `devvie check` in the project's root.** It prints the config in use, what each entry resolves to, and each problem after a `✗`. Read the config it names. Done when you know which case this is:
   - **Existing `devvie.toml`:** audit it. Its names, order, labels, `confirm` texts and omissions are the user's choices; keep them unless evidence contradicts them.
   - **Entries in the main config** (`~/.config/devvie/config.toml`): these are the first draft. Audit them the same way as you move them into `devvie.toml`.
   - **Neither:** write a new file.

2. **Trace the ports.** List every long-running dev script in the project's `package.json` files, workspaces included. Follow each from the script, through any wrapper script and tool config, to where its port is set. Done when each script has either a port with its evidence (`file:line`, or the tool's documented default) or a reason to leave it out.

3. **Compare, then edit.** Give every existing entry a verdict: *current*, *stale* or *missing*, with evidence. Edit only what is stale or missing. When everything is current, leave the file untouched.

4. **Register the project.** `devvie check` says if the main config doesn't list it: add a `[[project]]` with its `path` there. A worktree named `<folder>--<branch>` is covered by its main folder's entry. If the main config also has entries for this project, reduce them to the path once `devvie.toml` holds everything they did.

5. **Run `devvie check` again.** Done when it exits 0, or when each remaining `✗` is one only the user can fix, such as a variable missing from their `.env`.

6. **Report.** Open with *current*, *updated* or *created*. Then one line per service with its ports and their evidence, what changed and why, and anything you couldn't prove. Name database tasks worth adding, if any. Leave committing to the user.

## Schema

```toml
[[service]]                     # keeps running
name = "db"
script = "dev:db"
ports = ["8080 database"]

[[service]]
name = "web"
script = "dev"
ports = ["8888 netlify", "4323 astro"]
needs = ["db"]

[[task]]                        # runs once and exits
script = "db:reset"
needs = ["db"]
confirm = "Clears the local database."
```

| Key | Meaning |
| --- | --- |
| `script` | A `package.json` script, run with the package manager whose lockfile is present. |
| `run` | A shell command, for anything that isn't a script. Each entry has `script` or `run`, never both. |
| `name` | Defaults to `script`; required with `run`. No spaces or slashes. Shown in 9 columns, so keep it short. |
| `dir` | Folder to run in, relative to the root. `script` is looked up in that folder's `package.json`. |
| `ports` | A list of `"<port> <label>"`. The label says what listens there, in 11 columns or fewer. |
| `needs` | Names of services that must be up first. |
| `confirm` | A warning to show before running. |

Unknown keys are errors.

In the main config the same entries are `[[project.service]]` and `[[project.task]]`, under their `[[project]]`. Use that form when the user wants the repository free of a devvie file.

## What devvie expects

**Services**
- One service per process the user would stop or restart by itself. When `dev` only starts other scripts side by side, list those scripts instead.
- Enter starts every service in the project, so a service is something needed each time the user works on it.
- The script stays in the foreground. One that puts its server in the background looks as if it exited.
- The service opened in the browser goes last, with the browser's port first in its `ports`. That is the port devvie opens and shows in the project list.

**Ports**

devvie stops whatever holds a service's ports before starting it, and calls it up only once every port listed is open. A wrong port therefore stops someone else's server, then leaves this one "starting" forever. Choose the form by what happens in a second worktree:

- **Number:** the port is always the same. This includes a server that would move to a free port when something else depends on the number: a proxy target, an OAuth callback, a CORS list.
- **`$NAME`:** each checkout sets its own port in an env variable. devvie reads `.env`, then `.env.local`, in the checkout's root only. The value must be a number or a localhost URL.
- **`dynamic`:** the server moves to a free port by itself and nothing depends on which. It never counts as a clash, and devvie shows the number once it is open.

Whether a server moves or fails on a taken port is often undocumented, and differs between tools built on the same one: Astro moves, while Sanity Studio, also on Vite, fails. When the docs don't settle it, read the installed version in `node_modules` (`strictPort` for Vite).

A process that opens no port has no `ports`, such as a file watcher.

If the service is already running, `lsof -nP -iTCP -sTCP:LISTEN` is the strongest evidence. Ask before starting one to find out.

**Tasks**
- Tasks are opt-in: add one when the user asks for it, and otherwise suggest it in the report.
- Give a task `confirm` when it deletes data, or when the database it reaches comes from an env variable that could point at a remote one. Say which in the text.

**Env files** hold secrets. Read single variables by name, such as `rg -o '^VITE_PORT=.*' .env`, so nothing else reaches the transcript.
