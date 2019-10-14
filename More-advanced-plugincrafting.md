Plugin behaviour, or rather the behaviour of the annotated functions that make up your plugin, can easily be extended using *User Defined Attributes*. As of time of writing there are a few other UDAs with which you can limit when your functions fire.

## Bot commands

```d
struct BotCommand
{
    PrefixPolicy policy;
    string string_;
}
```

A *bot command* is the start of a message, delimited with (hardcoded) spaces, colons, exclamation and question marks. `string_` should be set with the string of the prefix you want to catch. It filters messages by *what they start with*.

```d
struct BotRegex
{
    PrefixPolicy policy;
    Regex!char engine;
}
```

A *bot regex* is like a bot command, except it takes a regular expression engine and is applied to the whole message. It can either be supplied a runtime regex engine, or a compile-time engine (`ctRegex!"..."`) for faster matching at the cost of compilation time and compiled binary size.

### Bot nickname prefixing commands
`PrefixPolicy` decides how a string must start for it to be considered a command. It has five settings;

* `direct` means there is no special start required, "hello" will match "hello".
* `prefixed` means the command should start with the *command prefix*, as configured in the configuration file under `[Core]`. The default is `!`, allowing for commands like `!hello`.
* `nickname` means it requires the bot nickname as prefix (`kameloso: hello`) and the function will not trigger without it -- except when targetted directly to the bot in `QUERY` events, where it is optional.

As such we can annotate a function that requires a string to be prefixed with the bot nickname, plus a command to control behaviour.

```d
@(IRCEvent.Type.CHAN)
@BotCommand(PrefixPolicy.nickname, "hello")
void onHello(MyPlugin plugin, const IRCEvent event)
{
    import std.stdio : writeln;
    writeln("Hello world!");
}
```

The above would be triggered by saying `kameloso: hello`.

```d
@(IRCEvent.Type.CHAN)
@BotCommand(PrefixPolicy.prefixed, "hello")
void onHello(MyPlugin plugin, const IRCEvent event)
{
    import std.stdio : writeln;
    writeln("Hello world!");
}
```

With `NickPolicy.direct` the above would be triggered by saying `!hello`, assuming `!` is set up to be the command prefix.

```d
@(IRCEvent.Type.CHAN)
@BotRegex(PrefixPolicy.direct, ctRegex!"\bhello\b")
void onHello(MyPlugin plugin, const IRCEvent event)
{
    import std.stdio : writeln;
    writeln("Hello world!");
}
```

Expressed as a regular expression, the above would be triggered if a message contained the word `hello`. You can replace the use of `ctRegex` with `.regex` if you want to use the runtime engine instead of the compile-time one.

`@BotRegex(PrefixPolicy.direct, "\bhello\b".regex)`

See the [D Wiki page on Regular Expressions](https://dlang.org/regular-expression.html) as well as the [Phobos page on std.regex](https://dlang.org/phobos/std_regex.html) for more information about crafting expressions.

## Privilege levels

The `PrivilegeLevel` UDA filters whether a user can access a function based on *who they are*. If the bot doesn't know, it will query the server for information and try to catch the account name.

* `admin`, or you; the bot's administrator(s).
* `whitelist`, or someone in your whitelist class list.
* `registered`, or anyone logged onto *services* (where possible).
* `anyone`, or simply everyone, but will still do account lookups.
* `ignore`, which will skip all checks.

Much like with the `BotCommand` and `BotRegex` UDAs but with sender being filtered, you can control who gets to trigger your functions.

```d
@(IRCEvent.Type.CHAN)
@(PrivilegeLevel.whitelist)  // <--
@BotCommand(PrefixPolicy.nickname, "hello")
void onHello(MyPlugin plugin, const IRCEvent event)
{
    import std.stdio : writeln;
    writeln("Hello world!");
}
```

The function will now trigger if someone says `kameloso: hello`, iff they are in your `whitelist`. It will also trigger if you say it, in the admin role, but never if someone outside does. The prefixing `kameloso:` will be optional if sent in a query.

## Channel policy

By default events will only be able to trigger your functions if they occur in a channel in your `homes` array, where applicable. Naturally this doesn't concern event types that don't have a channel, such as a reply to `WHOIS`, sent directly to you from the server.

You can annotate functions to work on any and all channels with the `ChannelPolicy` UDA.

```d
@(IRCEvent.Type.JOIN)
@(ChannelPolicy.home)
void onJoin(MyPlugin plugin, const IRCEvent event) { /* ... */ }
```

This function will only trigger on `JOIN`s to your home channels, and is the default behaviour if you don't specify a `ChannelPolicy`.

```d
@(IRCEvent.Type.JOIN)
@(ChannelPolicy.any)
void onJoin(MyPlugin plugin, const IRCEvent event) { /* ... */ }
```

This is the same function, but now it triggers on `JOIN`s in any channel your bot is in, even non-homes.

## Real examples composed

In `plugins/admin.d`:

```d
@(IRCEvent.Type.CHAN)
@(IRCEvent.Type.QUERY)
@(PrivilegeLevel.admin)
@BotCommand(PrefixPolicy.nickname, "sudo")
void onCommandSudo(MyPlugin plugin, const IRCEvent event) { /* ... */ }
```

This triggers on `CHAN` and `QUERY` events, only when sent by an `admin`, with a `nickname` bot prefix (`kameloso: `) only in `CHAN` events, and with the command string `sudo`.

In `plugins/chatbot.d`:

```d
@(IRCEvent.Type.CHAN)
@(PrivilegeLevel.whitelist)
@BotCommand(PreixPolicy.prefixed, "8ball")
void onCommand8ball(MyPlugin plugin, const IRCEvent event) { /* ... */ }
```

This triggers only on `CHAN` events sent by someone in your `whitelist`, with a `prefixed` command prefix and the command string `8ball`.

In `plugins/webtitles.d`, and note no `BotCommand`:

```d
@(IRCEvent.Type.CHAN)
@(PrivilegeLevel.whitelist)
void onMessage(MyPlugin plugin, const IRCEvent event) { /* ... */ }
```

This triggers on `CHAN` messages sent by anyone `whitelist`ed, with no command. This means it gets triggered on every message sent by that privilege level, with no filtering.

In `plugins/seen.d`:

```d
@(IRCEvent.Type.RPL_NAMREPLY)
@(ChannelPolicy.any)
void onNameReply(MyPlugin plugin, const IRCEvent event) { /* ... */ }
```

This triggers on `RPL_NAMREPLY`, an event that fires when you join a channel and lists everyone in it. It will be called when this happens for any and all channels the bot is in, even if it is not a home, due to `ChannelPolicy.any`. There is no command involved.