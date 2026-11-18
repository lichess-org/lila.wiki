# User interface

Javascripts and CSS:
```
ui/build --help
```

Read up on our [custom package.json properties](https://github.com/lichess-org/lila/tree/master/ui#about-packages) to learn how assets are built and linked.

# Translations

Workflow:

1. Add new new translation keys to `translation/source/site.xml` in British English.
2. Then regenerate translation keys for Scala: `pnpm run i18n-file-gen`
3. Also update translation typings and objects for Javascript: `ui/build`

Do not touch `translation/dest/`. New translations will automatically be applied to this directory from the [Lichess project on Crowdin](https://crowdin.com/project/lichess).

If an existing translation source needs more than a grammar fix, you should create a new key for your string. This lets Crowdin know that new translations are needed.

If you need to add a new file to `translation/source/` (for example to translate a completely new page), you also need to add the name of the file (without the extension):

* In `/build.sbt`:
[here](https://github.com/ornicar/lila/blob/3b38ffdbbedc2730746becbb4a4f076ddfb5274c/build.sbt#L79)
* You also need to run `pnpm run i18n-file-gen` to generate scala i18n keys as well as `.ui/build` to generate typescript i18n file definitions

For an in-depth explanation of how the whole translation system works, see [How translations work](How-translations-work).

# Puzzles

Import [some puzzle data](https://github.com/lichess-org/lila-db-seed).

# Forum

[Create the default categories](https://gist.github.com/kraktus/7a60362b6af362bb1bea0c1b6a212d15).

# Swiss

You need to install and run [bbpPairings](https://github.com/cyanfish/bbpPairings). Mind that Lichess uses [cyanfish](https://github.com/cyanfish) fork.

To set up a swiss tournament, you need to be a team leader. For the Lichess one's to be working properly it's advised to [create the team of the official Lichess swiss](https://gist.github.com/kraktus/92e302ed9fad705cd62d5c30343a5a95).

# Insights

1. [Download insights sample data](https://github.com/lichess-org/lila/files/6807098/insight.bson.zip).
2. run
```
mongorestore --db lichess-insight --collection insight insight.bson
```
3. Register an account named `thibault`.
4. Either play one rated game with it or hack [this function](https://github.com/ornicar/lila/blob/6048f3c4e223357ea99ed84ea4f0a82f251eb2fe/modules/insight/src/main/InsightApi.scala#L44).
5. Access to `http://localhost:9663/insights/thibault/`

# Using icons in source code

```
bin/gen/licon.py --help
```

# Font icon to SVG

Extract all fonts as SVG
```fontforge -lang=ff -c 'Open($1); SelectWorthOutputting(); foreach Export("svg"); endloop;' lichess.sfd```
Where `lichess.sfd` is https://github.com/lichess-org/lila/blob/master/public/font/lichess.sfd

# Accessibility

To activate Accessibility mode on lichess, press `tab` then `enter` on the homepage.

Most of the code is located in `ui/lib/src/nvui`, and it is then loaded as a plugin.