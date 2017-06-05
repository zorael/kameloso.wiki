Plugin behaviour, or rather the behaviour of the annotated functions that make up your plugin, can easily be extended using UDAs. As of time of writing there are two other UDAs with which you can limit when your functions fire.

## Prefix

    struct Prefix
    {
        NickPrefixPolicy nickPrefixPolicy;
        string string_;
    }

A *prefix* is the start of a message, delimited with (hardcoded) spaces, colons, exclamation marks and question marks. `string_` should be set with the string of the prefix you want to catch.

### Bot nickname as prefix
`NickPrefixPolicy` pertains to when you want the bot's nickname to be (part of) your prefix. With it you can control whether that is required or optional. It has four settings;

* `ignored` means no detection for a bot nick prefix should be performed. It is analogous to not specifying a prefix at all.
* `allowed` means it is optional; the bot nick prefix doesn't *need* to be there, but if it is then it is correctly sliced off the content. Then you can continue to deal with `event.content` without it being prefixed with `kameloso:`.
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

## Privilege levels

The second UDA filters whether a user can access a function based on their privilege level. It can either be

* `master` or you, the bot's administrator. It can currently only be held by one nickname, but it is easily extendable to support any number.
* `friend` or your whitelist of friends.
* `anyone`, or everyone not `master` nor `friend`.