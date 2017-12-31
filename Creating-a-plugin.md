Writing a plugin is very easy and only requires some small knowledge of how IRC events are handled. Refer to the page on `IRCEvent`\[[1]\] for more information on the kind of event *struct* you will be dealing with.

## Basic plugin template

A simple starter skeletal plugin would look like the following.

    import kameloso.plugins.common;
    import kameloso.ircdefs;

    final class MyPlugin : IRCPlugin
    {
        mixin IRCPluginImpl;
    }

This is enough. Everything else is the implementation of your plugin.

To get it to actually do something, create some functions and *annotate* them with the *user-defined attribute* (**UDA**\[[2]\]) *type* of `IRCEvent` you want them to trigger upon. It is as simple as adding a `@(IRCEvent.Type.SOMETYPE)` to your function signature. These should be placed at the top module level, and not as methods to your class.

    @(IRCEvent.Type.QUERY)
    void onQuery(const IRCEvent event)
    {
        writeln("I received a QUERY!");
        writeln("It was from: ", event.sender);
        writeln("The contents were: ", event.content);
    }

Compiled and restarted, the event handler we *mixed in* into your `IRCPlugin` will now automatically dispatch any incoming `QUERY` events to your new function. You can have several type annotations on the same function to have them trigger on several different events. You can also share type annotations with other functions in your plugin module; they will be executed in the order of their definitions, *assuming* you also add the UDA `@(Chainable)` to them. Else it will stop after executing the first matching function.

There are a few more kinds of annotations available. Please see the wiki page on [more advanced plugins](https://github.com/zorael/kameloso/wiki/More-advanced-plugins).

## Getting it up and running

Next you need to:

1. add the plugin module to the compilation process. Assuming use of `dub` to build the project, it should be enough to simply drop your source file into the `source/plugins` directory.
2. get the plugin imported into kameloso sources. This involves adding a *public* import to your module to the file `source/plugins/package.d`, next to the rest of the plugins. The order does not matter, but it won't be visible to the rest of kameloso if it isn't there, nor if the import is not a public one like the rest.
3. enable the plugin. Merely add the name of the plugin class to the `AliasSeq` list there in the same `package.d` file, and it should be automatically instantiated when connection is established.

Like so:

    /// Add plugins to this list to enable them
    public alias EnabledPlugins = AliasSeq!(
        PrinterPlugin,
        ConnectPlugin,
        ChanQueriesPlugin,
        AdminPlugin,
        ChatbotPlugin,
        NotesPlugin,
        SedReplacePlugin,
        CTCPPlugin,
        TwitchPlugin,
        SeenPlugin,
        MyPlugin,  // <---
    );

Save, compile and test!

[1]: https://github.com/zorael/kameloso/wiki/IRC-Event-structure
[2]: http://ddili.org/ders/d.en/uda.html