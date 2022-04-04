> Minor terminal knowledge required (traversing directories with `cd`, changing permissions with `chmod`).

### Download the program

Download `kameloso` from [**Releases**](https://github.com/zorael/kameloso/releases), then open up a terminal and navigate to where you saved it.

### Changing file permissions
```sh
chmod +x kameloso
```

This will make the `kameloso` file executable.

### Configuration file
```sh
./kameloso --gedit
```

This will create a new configuration file and open it with a **g**raphical text **edit**or (or whatever program you have set up to open `*.conf` files with). Now enter your server information, username, passwords and passes, home and guest channels, administrator accounts, etc. Take a minute to scroll down and see what settings there are to change.

> You can make it `kameloso --edit` if you want to use a terminal text editor, e.g. `vim` or `nano`.

### Twitch
If you want to connect to Twitch and have entered a Twitch server address (`irc.chat.twitch.tv`), at this point log into [`www.twitch.tv`](https://www.twitch.tv) in a browser with the account you want to connect as, then run the following.

```sh
./kameloso --set twitchbot.keygen
```

Then follow the on-screen instructions. If you have a bot account you want to use and you'd rather not log out your main account, simply use a private/incognito window.

### Done
```h
./kameloso
```

This will make the bot read the configuration file and connect to your server as you set it up to do.