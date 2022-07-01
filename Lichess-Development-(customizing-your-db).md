# Running spamdb

[python3.9+](https://www.python.org/) and the pymongo module are both required. If you don't have python3, use your package manager or the [downloads page](https://www.python.org/downloads/) to install it, then get pip3 and pymongo with command line:

```
python -m ensurepip --upgrade
# NOTE - On windows it might be "py -m ensurepip --upgrade"
pip3 install pymongo
```

The lila-db-seed/spamdb/spamdb.py script can do a few things.  Usage help:

```
cd spamdb
python3 ./spamdb.py --help
```
By default, the script will generate a new set of data from inputs in the provided arguments as well as the spamdb/data directory.  This data will be merged into your running mongodb instance at 127.0.0.1:27071 by default.  To customize connection details use the --uri argument.  Set the password for your users with the --password flag (otherwise they will all be "password").  Set the default background in user prefs with --user-bg (default is dark mode, use 400 for transparency).  For other options see spamdb.py --help.  Add or remove entries to the various .txt files in the data directory if you want to customize the trivial stuff in your Lila environment.

## Special users:

- lichess - ROLE_SUPER_ADMIN # check out the mod UI if you haven't seen it, very cool!
- admin - ROLE_ADMIN 
- shusher - ROLE_SHUSHER
- cheat-hunter - ROLE_CHEAT_HUNTER
- troll - marked as troll
- bot - marked as bot
- kid - they're just children, how could you checkmate children?
- wide - 20 W's in visible username, WGM title, and a patron to test css formatting for extremely wide usernames.
- and assorted others, student, coach, see spamdb/modules/user.py

## Normal users (password is "password"):

The normal users have all the data.  This includes notifications, ratings, follows, game histories, activity, timelines, blogs, forums, teams, tournaments.  Their usernames can be found and customized in data/users.txt.

## Caveats:
There are no indices for game or forum search yet.  This will be fixed never/soon.
