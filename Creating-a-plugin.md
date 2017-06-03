Writing a plugin is very easy and only requires some small knowledge of how IRC events are handled. Refer to the page on IRCEvents\[[1]\] for more information on the kind of event *struct* you will be dealing with.

## Basic plugin template

A simple starter plugin would look like the following.

    import kameloso.irc;
    import kameloso.plugins.common;

    mixin BasicEventHandlers;
    mixin OnEventImpl!__MODULE__;

    final class MyPlugin : IRCPlugin
    {
        mixin IRCPluginBasics;
    }

This is enough. Everything else is the implementation of your plugin. To get it to actually do something, create some functions and *annotate* them with the user-defined attribute (UDA\[[2]\]) *type* of `IRCEvent` you want them to trigger upon. It is as simple as adding a **@(IRCEvent.Type.SOMETYPE)** by your function signature.

    @(IRCEvent.Type.QUERY)
    void onCommandPrintQuotes(const IRCEvent event)
    {
        writeln("I received a QUERY!");
        writeln("It was from: ", event.sender);
        writeln("The contents were: ", event.content);
    }

Compiled and restarted, the event handler we *mixed in* will now automatically dispatch any incoming `QUERY` events to your new function. You can have several type annotations on the same function to have them trigger on several different events. You can also share type annotations with other functions in your plugin module; they will be executed in the order of their definitions.

There are a few more kinds of annotations available, but they're outside the scope for this simple tutorial. More on advanced plugins later.

## Getting it up and running

Next you need to:

1. add the plugin module to the compilation process. It should be enough to simply drop your source file into the `source/plugins` directory.
2. get the plugin imported into kameloso sources. This involves adding a *public* import to your module to the file `source/plugins/package.d`, next to the rest of the plugins. The order does not matter, but it won't be visible to the rest of kameloso if it isn't there, or if the import is not a public one like the rest.
3. have kameloso instantiate the plugin. This step is currently awkward and subject for improvement, but for the time being you want to open up `source/main.d` in a text editor, search it for `IrcPlugin[]` and add a `new MyPlugin(state)` to the list.

Save, recompile and test!

[1]: https://github.com/zorael/kameloso/wiki/IRC-Event-structure
[2]: http://ddili.org/ders/d.en/uda.html