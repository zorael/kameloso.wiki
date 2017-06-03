# IRC Event structure

## Server strings
Information from the IRC server comes in lines of humanly readable text.

    :nickname!~ident@some.address.net PRIVMSG #channel :Hello world!

kameloso *parses* those lines and populates an `IRCEvent` struct, with members containing information gleaned from the server line. It essentially picks out the tidbits of information the server sends and sorts them for easier use. Plugins don't have to deal with the raw server strings directly, instead they deal with the event *structs* passed to them. It is an abstraction layer.

## Layout
    struct IRCEvent
    {
        Type type;
        string raw;
        string sender, ident, address;
        string typestring, channel, target, content, aux;
        uint num;
        bool special;
        long time;
    }

### Member descriptions

* `type`, or of what *type* an event is. There is a big table of several hundred total types of events, though most are never really encountered. Event types include things like `CHAN` for channel messages, `QUERY` for private messages, `NICK` for when someone changes their nickname, `TOPIC` when someone chages topic, etc.
* `raw`, or a copy of the raw server string. This is kept not only for debugging purposes, but because most other string members are *slices* of the raw string. More on that later.
* `sender`, or from whom the event originated. This can be a user on the server you're connected to, or the server itself.
* `ident`, or the Identification protocol (IDENT) identifier of the sender. The server doesn't have one but all other users do. 
* `address`, or either the hostname or IP of the sender, depending on availability. All users have this, though some network services like `NickServ` may have theirs artificially changed. Some servers also provide *cloaks* that mask your real address, to provide anonymity and to show affiliation with projects.
* `typestring`, or the string name of the `type`. This is kept to avoid having to look up the name of the `type` whenever printing it to the terminal. It is merely for optimisation.
* `channel`, or in which channel the event took place, where applicable. It can also refer to which channel an event is targeted towards, such as the target of an `INVITE`. In either case it is always a channel, and it will be empty if the event doesn't really relate to any channel, such as a private message `QUERY`.
* `content`, or the main body of an event. For instance, in a `CHAN` or `QUERY` event this is the message sent. In a `KICK` event, it is the reason given.
* `aux`, or simply auxiliary information pertaining to the event. In a `CHANMODE` event where someone changes the `MODE` of something in a channel, `content` may house the *address mask* of a user, leaving `aux` to contain the mode change itself, such as `+o` for giving someone channel operator status.
* `num`, or the numeric value of a `NUMERIC` type. Some types don't come in easy human-readable text but rather as a three-figure number, which we parse into something that *is* readable and easy to reason about. The number itself remain in the `num` member.
* `special`, or whether the originating sender is a network service. Services are things like the nickname registration services `NickServ`, `AuthServ` and `Q`, and we can deduce their legitimacy during parsing. If they are the real deal, `special` will be set. The worth of this field is not apparent at the moment and it may be removed later.
* `time`, or simply a timestamp of when the event triggered.

### Slices

With some exceptions, all string members are *slices* of the raw string. A string is an array of characters; simply put, some row of characters in the computer memory. A slice is *part* of an array, with different starting points and stopping points, but still of the same array in memory. The immediate benefit of using slices as opposed to making a new array copy for each string member is performance. There's only ever that one array allocated, and the string members simply point at different parts of it. There is a very well-written chapter on slices in the Programming in D book\[[1]\] by Ali Cehreli, and it's freely available on the web.

## Plugins

For plugins this means that you will only ever have to deal with being passed `IRCEvent`s. You can easily write together some code that deals with `event.sender`, `event.content`, `event.channel` and so forth, without knowing anything but the mere basics of how IRC communication works. When you want to send something *to* the server, you need to know a bit more.

[1]: http://ddili.org/ders/d.en/slices.html