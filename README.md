# devvie

One terminal for every project's dev servers. Start a project and devvie stops
whatever holds its ports, waits for them to clear, starts the database, then
the web server.

```sh
blood build devvie.main --release -o ./devvie
ln -s "$PWD/devvie" ~/.local/bin/devvie
devvie
```

The first run writes an example `~/.config/devvie/config.toml` that explains every
setting. List your projects there, with each one's services and tasks, then start
devvie again. Worktrees named `<folder>--<branch>` are picked up automatically.

It is written in [Blood](https://github.com/anomalyco/blood) 0.0.19 and runs on
macOS. Projects that pin a Node version also need `fnm`.

## How it works

- **Servers outlive devvie.** Each runs in its own session, so closing devvie or
  its pane leaves it running, and the next devvie finds it again. There is no
  saved list of PIDs: every scan reads the process table (`src/scan.blood`).
- **Servers started elsewhere are shown too**, if they run under a `watch`
  folder. devvie only stops those after asking.
- **A red circle** on a stopped project means something already holds its ports;
  half red means only some of them. Its services panel shows which ports in red.
  Starting it still sorts that out.
- **Node versions** come from the checkout's `.nvmrc` or `.node-version`, through fnm.
- **Logs** are in `~/.local/state/devvie/<folder>.<service>.log`, overwritten on each start.

`DEVVIE_CONFIG` and `DEVVIE_STATE` point it at another config file and log
folder, which is how to try changes without touching real projects.

## Code

| File | Holds |
| --- | --- |
| `src/app.blood` | State and every decision, with no I/O |
| `src/scan.blood` | Reading processes, ports and folders |
| `src/system.blood` | Starting, stopping, logs |
| `src/view.blood` | Drawing |
| `src/config.blood`, `src/default_config.blood` | Config, worktrees and the starter config |
| `src/main.blood` | The loop joining them |

`vendor/batatui` is [batatui](https://github.com/orhun/batatui) v0.1.0 (`148b86c`),
unmodified apart from leaving out its `examples` and `tools`. It is vendored because Blood refuses it as
a Git dependency: its demo `main` asks for whole-machine access.

## Licence

[MIT](LICENSE). batatui keeps its own MIT licence in `vendor/batatui/LICENSE`.
