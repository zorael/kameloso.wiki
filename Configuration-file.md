The generated `.conf` configuration file is of an INI-like format of entries and values, separated with whitespace. Each entry is placed in a section, underneath a header in the form of `[HeaderName]`.

The default location of the file varies between platforms.

Open it up and peruse it to get an idea of what settings are available.

```ini
# kameloso v1.4.0 configuration file (2019-Sep-30 01:27:05)

[IRCClient]
nickname                kameloso
user                    kameloso
ident                   NaN
realName                kameloso IRC bot

[IRCBot]
#account
#password
#pass
quitReason              beep boop I am a bot
admins                  zorael
homes                   #home
channels                #otherChannel

[IRCServer]
address                 irc.freenode.net
port                    6667

[Core]
monochrome              false
reconnectOnFailure      true
brightTerminal          false
ipv6                    true
hideOutgoing            false
colouredOutgoing        true
saveOnExit              false
endlesslyConnect        false
prefix                  "!"

...
```

Strings may be optionally quoted.