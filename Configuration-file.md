The generated `.conf` configuration file is of an `.ini` file-like format of entries and values, separated with whitespace. Each entry is placed in a section, underneath a header in the form of `[HeaderName]`.

The default location of the file varies between platforms.

Open it up and peruse it to get an idea of what settings are available.

```ini
# kameloso v3.0.0-rc.4 configuration file (2022-Apr-04 19:44:32)

[IRCClient]
nickname                    myNickname
user                        myuser
realName                    John Doe

[IRCBot]
account                     myNickname
password                    hunter2
#pass
quitReason                  Poof!
partReason                  Poof!
admins                      normalNick
homeChannels                #localfriends
guestChannels               #d,##networking

[IRCServer]
address                     irc.libera.chat
port                        6697

[Connection]
ipv6                        true
#privateKeyFile
#certFile
#caBundleFile
ssl                         true
receiveTimeout              1000
messageRate                 1.2
messageBurst                3

[Core]
monochrome                  false
brightTerminal              false
preferHostmasks             false
hideOutgoing                false
colouredOutgoing            true
saveOnExit                  false
exitSummary                 false
eagerLookups                false
prefix                      "!"

...
```

Strings may be optionally quoted.