## Overview

We recommend using `devenv` to run Lichess locally. `devenv` is a tool for creating reproducible development environments across different platforms like Linux, MacOS, and Windows.

## Prerequisites

1. Install Nix with [these instructions](https://nixos.org/download)
2. Install `devenv` with:
```bash
nix profile install nixpkgs#devenv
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

3. (First time only) Create the MongoDB indices:
```bash
mongosh lichess < bin/mongodb/indexes.js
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