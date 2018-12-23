On Posix systems (Linux, OSX, similar) the `Pipeline` plugin gets compiled. It creates a special file (a named pipe, or *fifo*) to which you can send text to either send commands to the server, or to control the bot. It will be named `[bot name]@[server address]`.

## To the server

Sending strings to the server is as easy as just piping strings into the fifo. Assuming a nickname of `kameloso` and a server of `irc.freenode.net`;

```bash
$ echo "PRIVMSG #channel :Hello world!" > kameloso@irc.freenode.net
```

## To the bot

Strings that begin with a `:` colon are treated differently and are broadcasted to plugins. As of time of writing (2018-12-23), only the **Admin** plugin listens to commands piped this way.

* `:admin status`: (debug) Prints some runtime information about the current bot.
* `:admin users`: (debug) Prints a list of all known (tracked) users.
* `:admin user [nickname]`: (debug) Prints the known information about a given user.
* `:admin user [nickname]`: (debug) 
* `:admin user [nickname]`: (debug) 
* `:admin user [nickname]`: (debug) 
* `:admin user [nickname]`: (debug) 