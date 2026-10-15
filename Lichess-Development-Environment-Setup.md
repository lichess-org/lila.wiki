## Overview

We recommend using `devenv` to run Lichess locally. `devenv` is a tool for creating reproducible development environments across different platforms like Linux, MacOS, and Windows.

## Prerequisites

1. Install Nix with [these instructions](https://nixos.org/download)
1. Ensure `experimental-features = nix-command flakes` are enabled in `nix.conf` (then restart `nix-daemon`)
1. Install `devenv` with:
```bash
nix profile add nixpkgs#devenv
```

## Starting `lila`

1. Navigate to the `lila` repository then start a new `devenv shell` which will automatically install dependencies. The first time will take some time, but subsequent runs will be faster.
```bash
devenv shell
```

2. Start up the `lila` dependencies, which include MongoDB and Redis:
```bash
devenv up
```

3. (First time only) **Seed the database.** You can use [lila-db-seed](https://github.com/lichess-org/lila-db-seed) to seed your local database with dummy data. [use the `spamdb.py` script to populate your database](Lichess-Development---customizing-your-db) (requires python 3.9+).
```
git clone https://github.com/lichess-org/lila-db-seed
cd lila-db-seed
python3 spamdb/spamdb.py --help
```

4. Run the UI in watch mode which will auto-recompile on changes with:
```bash
pnpm install
ui/build -w
```

5. Run `lila`:
```bash
./lila.sh
```
And at the prompt:
```bash
compile
run
```

6. Once it is running, visit http://127.0.0.1:9663/

## Known limitations

We will be improving our `devenv` over time to include more of the full Lichess stack automatically, but for now, if you'd like access to other peripheral services such as `lila-ws` for websocket functionality (including playing games), then you can:
1. Install and run MongoDB v8.x ([instructions](https://www.mongodb.com/docs/manual/administration/install-community-linux/?linux-distro=rhel&linux-method=pkg), [WSL2](https://stackoverflow.com/questions/62495999/installing-mongodb-in-wsl)) and Redis ([instructions](https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/)) locally rather than via `devenv up`
2. Run [`lila-ws`](https://github.com/lichess-org/lila-ws) inside a `devenv shell`

This will ensure that `lila` and `lila-ws` are sharing MongoDB and Redis.