## Parsing and `IRCEvent`s

The IRC parsing has been split into a separate library. Please see the [dialect wiki entry](https://github.com/zorael/dialect/wiki/Anatomy-of-an-IRC-Event) for more information on `IRCEvent`s.

## Plugins

Plugins will only ever have to deal with being passed `IRCEvent`s. You can easily write together some code that deals with `event.sender`, `event.content`, `event.channel` and so forth, without knowing anything but the mere basics of how IRC communication works.

A skeletal plugin is 20 lines of code. You write it as a D module, with top-/module-level functions as you want your implementation to be. Then you merely annotate said functions with what kind of `IRCEvent.Type` you want the function to be triggered on. You don't need to register any callbacks, though you can register *Fibers* to be called on specified `IRCEvent.Type`s.

```d
module myplugin;

import kameloso.irc;
import kameloso.plugins.common;
import std.stdio;

final class MyPlugin : IRCPlugin
{
    mixin IRCPluginImpl;
}

@(IRCEvent.Type.CHAN)
@(ChannelPolicy.any)
@BotCommand(PrefixPolicy.nickname, "hello")
void onHello(MyPlugin plugin)
{
    writeln("Hello world!");
}
```