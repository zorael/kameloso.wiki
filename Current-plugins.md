This is a list of the current plugins as of 2018-12-27. It is not automatically generated, so some commands may be missing. Furthermore, some commands may be gated to only be available in debug builds.

# admin
This is a plugin with administrative and debugging features. It is not mandatory in any sense but it does allow for some remote control of the bot. It can be safely disabled or removed if not needed.

It supports the following commands:
* `user`: Query the bot for information about a user, output to the local terminal.
* `save`/`writeconfig`: Save current configuration to disk.
* `users`: Query the bot for information about all users known to the Admin plugin, output to the local terminal.
* `sudo`: Send a text string to the server (knowledge of IRC server strings necessary).
* `quit`: Ask the bot to terminate cleanly.
* `addhome`: Add a home directory for the bot to operate in.
* `delhome`: Delete a home directory.
* `whitelist`: Add an account (or nickname) to the whitelist, to allow them to trigger bot commands gated behind whitelist checks.
* `dewhitelist`: Remove an account from the whitelist.
* `blacklist`: Blacklist an account (or nickname) so they may not trigger the bot.
* `deblacklist`: Remove an account from the blacklist.
* `resetterm`: Prints a terminal reset character to the local terminal, to recover if it has entered binary mode.
* `printraw`: Toggles printing all incoming raw IRC strings.
* `printbytes`: Toggles printing all incoming IRC messages split into bytes, for diagnostics.
* `asserts`: Toggles formatting assert blocks for all incoming IRC events, for copy/pasting into unit tests.
* `join`: Tells the bot to join a channel (but not set it as a home).
* `part`: Tells the bot to part from a channel.
* `set`: Change a setting in the `plugin.setting=value` form.
* `auth`: Reauthenticates with services.
* `status`: Queries the bot for some basic internal bot status, output to the local terminal.

# automode
The Automode plugin automatically changes modes of users in channels as per saved definitions. Definitions are saved in a JSON file.

It supports the following commands:
* `addmode`
* `delmodes`/`clearmodes`
* `printmodes`
* `hello`/`op`

# bashquotes
The Bash Quotes plugin fetches quotes from `www.bash.org` and displays them in a channel (or to a private query). It can fetch a random one or one by quote ID.

It supports the following commands:
* `bash`

# chatbot
The Chatbot plugin provides common chat functionality. This includes magic 8ball and some other toy miscellanea, as well as the `help` command with which you can query the bot for a list of available commands.

It supports the following commands:
* `say`/`echo`
* `8ball`
* `help`

# notes
The Notes plugin allows people to leave messages to each other, for offline communication and such.

It supports the following commands:
* `note`/``addnote`
* `printnotes`
* `reloadnotes`
* `fakejoin`

# pipeline
The Pipeline plugin reads from a local named pipe (FIFO) for messages to send to the server. It is only available on Posix-like systems (Linux, OSX, ...).

A new feature is the possibility to send messages directly to plugins, as another form of remote control. Piped messages starting with a `:` colon are broadcast as messages aimed for a plugin. The `admin` plugin can be controlled this way.

```bash
$ echo 'PRIVMSG #d :Hello world!' > kameloso@irc.freenode.net
$ echo ':admin status' > kameloso@irc.freenode.net
$ echo ':admin user harbl' > kameloso@irc.freenode.net
$ echo ':admin save' > kameloso@irc.freenode.net
```

It has no commands.

# printer
The Printer plugin takes all `kameloso.ircdefs.IRCEvent`s and prints them to the local terminal, formatted and optionally in colour.

This used to be part of the core program, but with UDAs it's easy to split off into its own plugin.

It has no commands.

# quotes
The Quotes plugin provides the ability to save and replay user quotes.

These are not currently automatically replayed, such as when a user joins, but can rather be actively queried by use of the `quote` verb.

It supports the following commands:
* `quote`
* `addquote`
* `printquotes`
* `reloadquotes`

# reddit
The Reddit plugin takes an URL and looks it up on Reddit, to see if it has been posted there.

It does this by simply appending the URL to https://www.reddit.com/, which makes Reddit either redirect you to a login page, to a submit-this-link page, or to a/the post that links to that URL.

It supports the following commands:
* `reddit`

# sedreplace
The SedReplace plugin stores a buffer of the last said line of every user, and if a new message comes in with a sed-replace-like pattern in it, tries to apply it on the original message as a regex replace.

It does not take any commands per se but rather listens for messages with patterns matching `s/foo/bar/`, `s#foo#bar#` and `s|foo|bar|`.

# seen
The Seen plugin implements `seen` functionality; the ability for someone to query when a given nickname was last seen online.

It supports the following commands:
* `seen`
* `printseen`

# twitchbot (disabled by default)
The TwitchBot plugin is an experimental, proof-of-concept bot for Twitch chat. It is largely untested.

It supports the following commands:
* `start`
* `stop`
* `uptime`
* `vote`/`poll`
* `oneliner`
* `admin`

# webtitles
The Webtitles plugin catches HTTP URL links in a channel, connects to its server and and streams the web page itself, looking for the web page's title. This is then reported to the originating channel or personal query.

It does not take any commands but rather listens for messages that look like HTTP URLs.