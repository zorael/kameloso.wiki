Creating a plugin is very easy and only requires some small knowledge of how IRC events are handled. Refer to the page on IRCEvents for more information.

To add your plugin you need only include it in the build process, append it to the list in `main.d` where they are instantiated, and compile.

Annotate your functions with the kind of `IrcEvent.Type` they want.

Flesh out this section.