## Overview

We recommend using `devenv` to run Lichess locally. `devenv` is a tool for creating reproducible development environments across different platforms like Linux, MacOS, and Windows (WSL2).

## Prerequisites

**Hardware:**

At least 8 GB of RAM and a CPU with 64-bit architecture.

**Software:**

1. Install Nix package manager with [these instructions](https://nixos.org/download)
2. In `nix.conf`*, ensure `experimental-features = nix-command flakes` are enabled, then restart `nix-daemon`<br />\* _Found under `/etc/nix/` in multi-user installations, or `~/.config/nix/` in single-user installations_
3. Install `devenv` with:
   ```bash
   nix profile add nixpkgs#devenv
   ```
4. Clone the repositories:
   ```bash
   git clone --recursive https://github.com/lichess-org/lila.git
   git clone https://github.com/lichess-org/lila-ws.git
   cd lila
   ```



## Starting `lila`

1. Start a new `devenv shell` in the `lila` directory which will automatically install dependencies. The first run will take some time, but subsequent runs will be faster.
   ```bash
   devenv shell
   ```
2. Start up the `lila` dependencies:
   ```bash
   devenv up
   ```
   You can keep the devenv process manager running in this terminal in order to start/stop/view logs of various processes.
3. Visit https://lila.localhost/ which will instruct you to start `lila`. You can do so by arrowing down to `lila` in the devenv process manager and pressing <kbd>Ctrl</kbd>+<kbd>R</kbd>, or by running in a new terminal:
   ```bash
   devenv processes start lila
   ```
4. Build the UI by similarly arrowing down to `ui` and pressing <kbd>Ctrl</kbd>+<kbd>R</kbd>, or by running in a new terminal:
   ```bash
   devenv shell
   pnpm install
   ui/build -w
   ```
   The `-w` flag builds in watch mode, meaning that when you make changes to the frontend the UI will auto-recompile. The devenv `ui` process also runs in watch mode.
5. Once you see `Listening for HTTP on /[0:0:0:0:0:0:0:0]:9663` in the `lila` logs, refresh https://lila.localhost/. It might take some time to compile `lila` before the server comes up.
6. (First time only) In a new terminal, seed your local database with dummy data using [lila-db-seed](https://github.com/lichess-org/lila-db-seed).
   ```bash
   devenv shell
   seed
   ```
7. (Optional) By default, `lila-ws`, the service that handles WebSocket connections, is not started. If you require its functionality (e.g. you would like to play chess games) then you can start it via the devenv process manager (`devenv up`, arrow to `lila-ws`, <kbd>Ctrl</kbd>+<kbd>R</kbd>).

## Stopping `lila`

Quitting `devenv up` with <kbd>Ctrl</kbd>+<kbd>C</kbd> or <kbd>q</kbd> will just detach it and leave processes running in the background.

To stop everything including the process manager, run the inverse of `devenv up`:

```bash
devenv down  # short for "devenv processes down"
```

You can also stop specific processes:

```bash
devenv processes stop lila      # stop a single process
devenv processes stop           # stop all processes (manager stays up, idle)
devenv processes restart lila   # restart a single process
```