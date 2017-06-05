Plugin behaviour, or rather the behaviour of the annotated functions that make up your plugin, can easily be extended using UDAs. As of time of writing there are two other UDAs with which you can limit when your functions fire.

## Prefix

    struct Prefix
    {
        NickPrefixPolicy nickPrefixPolicy;
        string string_;
    }

A *prefix* is the start of a message, delimited with (hardcoded) spaces, colons, exclamation marks and question marks. `string_` should be set with the string of the prefix you want to catch.

### Bot nickname as prefix
`NickPrefixPolicy` is for when you want the bot's nickname to be (part of) your prefix. With it you can control whether that is required or optional. It has four settings;

* `ignored` means no detection for a bot nick prefix should be performed. It is analogous to not specifying a prefix at all, and the option may be removed in the future.
* `allowed` means it is optional; the bot nick prefix doesn't *need* to be there, but if it is then it is correctly sliced off the content. Then you can continue to deal with `event.content` without it being prefixed with `kameloso:` (or whatever the bot's nickname is set to).
* `required` means it requires the bot nick prefix and the function will not trigger without it, except when targetted directly to the bot in `QUERY` events, where it is optional.
* `hardRequired` means the bot nick prefix is always required, even in `QUERY`.

As such we can annotate a function that requires a string to be prefix with the bot nick plus a string prefix to control behaviour.

    @(IRCEvent.Type.CHAN)
    @Prefix(NickPrefixPolicy.required, "hello")
    void onHello(const IRCEvent event)
    {
        import std.stdio : writeln;

        writeln("Hello world!");
    }

The above would be triggered by saying `kameloso: hello`.

## Privilege levels

The second UDA filters whether a user can access a function based on who they are.

* `master`, or you; the bot's administrator. It can currently only be held by one nickname, but it is easily extendable to support any number.
* `friend`, or someone in your whitelist of friends.
* `anyone`, or simply everyone not `master` nor `friend`.

Much like with the `Prefix` UDA but with sender being filtered, you can control who gets to trigger your functions.

    @(IRCEvent.Type.CHAN)
    @(PrivilegeLevel.friend)
    @Prefix(NickPrefixPolicy.required, "hello")
    void onHello(const IRCEvent event)
    {
        import std.stdio : writeln;

        writeln("Hello world!");
    }

The function will now trigger if someone says `kameloso: hello`, iff they are in your `friends` list. It will also trigger if you say it, in the master role, but never if someone outside does. The prefixing `kameloso:` will be optional if sent in a query.

## Real examples composed

In `plugins/admin.d`:

    @(IRCEvent.Type.CHAN)
    @(IRCEvent.Type.QUERY)
    @(PrivilegeLevel.master)
    @Prefix(NickPrefixPolicy.required, "sudo")
    void onCommandSudo(const IRCEvent event) { /* ... */ }

This triggers on `CHAN` and `QUERY` events, only when sent by `master`, with a `required` bot prefix (`kameloso:`) only in `CHAN` events, and with the prefix string `sudo`.

In `plugins/chatbot.d`:

    @(IRCEvent.Type.CHAN)
    @(PrivilegeLevel.friend)
    @Prefix(NickPrefixPolicy.required, "8ball")
    void onCommand8ball(const IRCEvent event) { /* ... */ }

This triggers only on `CHAN` events sent by a `friend`, with a `required` bot prefix and the prefix string `8ball`.

In `plugins/webtitles.d` and note no `Prefix`, making it trigger on all messages from friends or up
:

    @(IRCEvent.Type.CHAN)
    @(PrivilegeLevel.friend)
    void onMessage(const IRCEvent event) { /* ... */ }

This triggers on `CHAN` messages sent by any `friend`, with no prefix. This means it gets triggered on every message sent by that privilege level, with no filtering.