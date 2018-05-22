## Server strings
Information from the IRC server comes in lines of humanly readable text.

    :nickname!~ident@some.address.net PRIVMSG #channel :Hello world!

kameloso *parses* those and populates an `IRCEvent` struct, with members containing discrete bits of information gleaned from the server line. It essentially picks those out and sorts them for easier use. Plugins don't have to deal with the raw server strings directly; instead they deal with the event *structs* passed to them. It is an abstraction layer.

## Layout

```d
struct IRCEvent
{
    Type type;
    string raw;
    IRCUser sender;
    IRCUser target;
    string channel;
    string content;
    string aux;
    string tags;
    uint num;
    long time;
}
```

```d
struct IRCUser
{
    string nickname;
    string alias_;
    string ident;
    string address;
    string account;
    string badge;
    string colour;
    long lastWhois;
    int refcount;
    Class class_;
}
```

### Member descriptions

The `IRCEvent`:
* `type`, or of what *kind* an event is. There is a big table of several hundred total types of events, though most are never really encountered. Event types include things like `CHAN` for channel messages, `QUERY` for private messages, `NICK` for when someone changes their nickname, `TOPIC` when someone chages topic, etc.
* `raw`, or a copy of the raw server string. This is kept not only for debugging purposes, but because most other string members are *slices* of the raw string. More on that later.
* `sender`, an `IRCUser` representing the person from whom the event originated. As an implementation detail this can be a user on the server you're connected to, or the server itself (despite it being an `IRCUser`).
* `target`, likewise an `IRCUser` though representing the target of the event, where such makes sense.
* `channel`, or in which channel the event took place, where applicable. It can also refer to which channel an event is targeted towards, such as the target of an `INVITE`. In either case it is always a channel, and it will be empty if the event doesn't really relate to any channel, such as a private message `QUERY`.
* `content`, or the main body of an event. For instance, in a `CHAN` or `QUERY` event this is the message sent. In a `KICK` event, it is the reason given.
* `aux`, or simply auxiliary information pertaining to the event. In a `CHANMODE` event where someone changes the `MODE` of something in a channel, `content` may house the *address mask* of a user, leaving `aux` to contain the mode change itself, such as `+o` for giving someone channel operator status.
* `tags`, or the **IRCv3** tags\[[1]\] that accompany the message. These are prepended before the actual server strings on some servers; mainly Twitch, where they contain information about events like hostings and subsciptions.
* `num`, or the numeric value of a `NUMERIC` type. Some types don't come in easy human-readable text but rather as a three-figure number, which we parse into something that *is* readable and easy to reason about. The number itself remain in the `num` member.
* `time`, or simply a timestamp of when the event triggered.

The `IRCUser`:
* `nickname`, simply the nickname of the user in question.
* `alias_`, or the *display name* of the user. In some cases a user may have an alternative representation, such as with many Twitch events. This is stored here.
* `ident`, or the Identification protocol (`IDENT`) identifier of the user. The server doesn't have one but all other users do.
* `address`, or either the hostname or IP of the sender, depending on availability. All users have this, though some network services like `NickServ` may have theirs artificially changed. Some servers also provide *cloaks* that mask your real address, to provide anonymity and to show affiliation with projects. If the `IRCUser` is the server, the server's address is stored here, and the nickname is blank.
* `account`; what *services account* the user is logged on as. It is the main way for the bot to uniquely identify people.
* `badge`, or what Twitch "badge" a user has. This could easily be expanded on and have applied to operators on normal server channels, but for now it's Twitch-only.
* `colour`, or what colour the sender name should be printed in. This is another thing on Twitch servers, where users are assigned a username colour.
* `lastWhois`, or the timestamp when this user was last `WHOIS`ed.
* `refcount`, or in how many channels we can currently see this user is in. If it ends up `0` the user can be safely forgotten.
* `class_`, or what classifier the user has. It can be `anyone`, which is just anyone. It can also be `whitelist`, `blacklist`, `admin` -- or the special case `special`, where the user is a network service. Services are things like the nickname registration services `NickServ`, `AuthServ` and `Q`.

### Slices

With some exceptions, all string members are *slices* of the `raw` string. A string is an array of characters; simply put, some row of characters in the computer memory. A slice is *part* of an array, with different starting points and stopping points, but still of the same array in memory. The immediate benefit of using slices as opposed to making a new array copy for each string member is performance. There's only ever that one array allocated, and the string members simply point at different parts of it. There is a very well-written chapter on slices in the **Programming in D book**\[[2]\] by Ali Cehreli, and it's freely available on the web.

## Plugins

For plugins all this means that you will only ever have to deal with being passed `IRCEvent`s. You can easily write together some code that deals with `event.sender`, `event.content`, `event.channel` and so forth, without knowing anything but the mere basics of how IRC communication works.

A skeletal plugin is less than 10 lines of code. You write it as a D module, with top-/module-level functions as you want your implementation to be. Then you merely annotate said functions with what kind of `IRCEvent.Type` you want the function to be triggered on. You don't need to register any callbacks.

[1]: http://ircv3.net/specs/core/message-tags-3.2.html
[2]: http://ddili.org/ders/d.en/slices.html