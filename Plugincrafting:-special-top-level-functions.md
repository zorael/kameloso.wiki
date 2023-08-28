On certain events, the bot will call specific top-level functions in all plugin modules. They are not called if they are not available, so there's no need to define empty ones.

Preferably do not use your plugin's constructors and destructors. Notably, any action that invokes the garbage collector in the destructor is likely to cause the program to crash.


### `void setup(MyPlugin plugin)`

This is called to set up the plugin and acts as a post-connection-established plugin constructor.

### `void teardown(MyPlugin plugin)`

This is the opposite of `setup` and acts as a plugin destructor. Use it to shut down cleanly at any point.

### `void initResources(MyPlugin plugin)`

This is called very early, before connection is attempted (but after address resolution), to let plugins initialise their resources; files or otherwise. It should create them if they don't exist, but preferably not read them into memory. (Do that at `setup`.)

### `bool initialise(MyPlugin plugin)`

This is called in the plugin constructor. Returning false conveys the meaning that "initialisation failed", and that the program should abort and exit.

### `void postprocess(MyPlugin plugin, ref IRCEvent event)`

This is called after an event has been parsed but before it is passed to plugins to react upon, to let plugins modify the event before it is passed around.

### `void onBusMessage(MyPlugin plugin, string header, shared Sendable content)`

This is called when a boxed bus message is sent between plugins. Use the header string to determine whether or not it was aimed toward your plugin.

### `void reload(MyPlugin plugin)`

This is called when a call to *reload* plugins comes along. What this does is implementation-defined, but it is generally used to re-read resource files.

### `bool tick(MyPlugin plugin)`

This is called once per main event loop iteration. Its use is situational. Returning true conveys the meaning "something happened, check concurrency messages".