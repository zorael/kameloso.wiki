The generated `.conf` configuration file is of an INI-like format of entries and values, separated with whitespace. Each entry is placed in a section, underneath a header in the form of `[HeaderName]`.

The default location of the file varies between platforms.

Open it up and peruse it to get an idea of what settings are available.

```ini
# kameloso v1.8.2 configuration file (2020-Jun-06 17:53:21)

[IRCClient]
nickname                myNickname
user                    myUser
realName                John Doe

[IRCBot]
#account
#password
#pass
quitReason              kameloso IRC bot v$version @ $source
partReason              kameloso IRC bot v$version @ $source
admins                  normalNick
homeChannels            #localfriends
guestChannels           #d,#freenode

[IRCServer]
address                 irc.freenode.net
port                    6697

[Connection]
reconnectOnFailure      true
endlesslyConnect        true
ipv6                    true
#privateKeyFile
#certFile
#caBundleFile
ssl                     true

[Core]
monochrome              false
brightTerminal          false
preferHostmasks         false
hideOutgoing            false
colouredOutgoing        true
saveOnExit              false
exitSummary             true
eagerLookups            false
prefix                  "!"

...
```

Strings may be optionally quoted.