## Getting started

First, install the [tools described on the main onboarding page](/lichess-org/lila/wiki/Lichess-Development-Onboarding#tools-and-dependency-managers).

There are three main types of code that UI contributors need to be aware of:

* **scala** - see https://internet for help with this
* **javascript** - mostly built from [typescript](https://www.typescriptlang.org/docs/handbook/intro.html) sources with the `.ts` extension
* **css** - compiled from [SASS](https://sass-lang.com/documentation/) sources with the `.scss` extension

This guide will focus on javascript and css built from source in the [top level `ui` directory in lila](https://github.com/lichess-org/lila/tree/master/ui) in lila.  This code is commonly referred to as the _client_.

***

## Building the client

The main build script is [`ui/build`](https://github.com/lichess-org/lila/blob/master/ui/build).  You run it, unsurprisingly, by typing `<path-to-lila>/ui/build` from any directory.  

The truly observant among us will eventually notice that this script takes ages to run.  This wiki mainly focuses on how to speed things up.

You should learn about [yarn](https://yarnpkg.com/getting-started) which was created by facebook, probably because they were not satisfied with the volume of cached files that [npm](https://docs.npmjs.com/about-npm) maintains and sought to increase it somehow.  For our purposes their capabilities are mostly the same.  They also don't like each other and get in unruly brawls about package lock files so you should stick to yarn for lila unless you know what you're doing.

## Speeding up builds
First get as much done as possible in your browser inspector.  Tinker with css, inspect your js objects, whatever.  When you're ready to apply changes to code:

* **css** - From the `ui` directory, type `yarn gulp css`.  You can also background that.  Any changes you make to scss files will be incrementally compiled and the changes will be visible after a hard reload of your browser.  You're done.

* **javascript** - In many `ui` module subdirectories, you can simply type `yarn run dev` and see the changes immediately after a hard reload.  Sometimes you need to run `yarn run plugin-dev <plugin>`, or `yarn run all-dev` (when available).  Inspect the `package.json` and `rollupconfig.mjs` files in the relevant module directory to find out for sure, but `analyse`, `site`, `round`, `chart`, and `mod` are split into plugins.  The rest you can handle with `yarn run dev`.  

For example, changes applied by the following commands are all visible after a hard browser reload or server restart:

* `cd <lila>/ui; yarn gulp css` - watches all scss files in ui/* and rebuilds as needed
* `cd <lila>/ui/lobby; yarn run dev` - builds the lobby module
* `cd <lila>/ui/site; yarn run all-dev` - builds the site module (including all plugins)
* `cd <lila>/ui/chart; yarn run plugin-dev game` - builds the `game` plugin in `chart`.  `yarn run dev` won't cut it here.

## Look Mom, no hands!

At this point you might wonder, why do I have to run these yarn commands every time I change something?  Why can't I have incremental compilation just like `yarn gulp css` does for css?  You can.  Simply add `--watch` to the end of your `yarn` command to trigger a fast recompile every time you change a source in that module.  So the above examples become:

* `yarn run dev --watch` (in lobby)
* `yarn run all-dev --watch` (in site)
* `yarn run plugin-dev game --watch` (in chart)

And so on.  If you don't want to open multiple terminals, you can safely background one or more of those processes.

***

## Customizing linked npm/yarn modules

What about when you need to make changes to an included module such as chessground?  For that, you can use `yarn link`.  In a nutshell, download the repo you want to modify to `<local-package-version>`, make your changes, and recite whatever bizarre incantations are required to build it.  Then do the following:

1. `cd <local-package-version>`
2. `yarn link`
3. `cd <lila>` - the main lila project directory (not ui or ui/*)
4. `yarn link <name-of-the-package-in-package-json>`

This creates a symlink to `<local-package-version>` in the secret `~/.config/yarn/link` directory and creates a symlink in <lila>`/node_modules/<name-of-package>` that points to it.  You will also need to rollup (build) whatever `ui` module or plugin references the package.  Note that `yarn run ... --watch` should pick up changes in the linked package so if you have things set up right, you might not need to do anything but force reload the browser to see new changes in your linked package.

***

## Here are some useful links for UI development:

* [Symbols you can use on lichess webpages](https://lichess.org/assets/oops/font.html) (defined in `public/font/lichess.sfd`)