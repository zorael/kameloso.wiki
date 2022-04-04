> Minor console knowledge required (traversing directories with `cd`).

### Download the program
Download `kameloso.exe` from [**Releases**](https://github.com/zorael/kameloso/releases), then open up a `cmd.exe` or **Powershell** console window and navigate to where you saved it. If it warns that it blocked the download of a dangerous file, just override it and download anyway. It's safe. It just doesn't seem to like D programs for some reason.

### Generate a configuration file
```sh
kameloso.exe --save
```

This will create a new configuration file `kameloso.conf`, in `%APPDATA%\kameloso`. Copy/paste that text into a file manager address bar to navigate there. Then back to the console window.

### OpenSSL and certificate bundles
```sh
kameloso.exe --get-openssl --get-cacert
```

This will open the download page for **OpenSSL for Windows** in your web browser. Scroll down and download **v1.1.1 Light** (not **v3.0.x**), open it and opt to *install to Windows system directories* when asked. Whether you go with the `EXE` or the `MSI` file doesn't matter.

It will also download a `cacert.pem` file in a second tab. Place it in `%APPDATA%\kameloso` next to the configuration file. Use the file manager.

### Setting `cacert.pem`
```sh
kameloso.exe --cacert cacert.pem --save
```

This will set the certificate bundle filename in the configuration file to `cacert.pem` and save the changes. Since we didn't supply an absolute path it will look for it in the configuration directory, to where you hopefully moved it.

### Notepad
```sh
kameloso.exe --gedit
```

This will open the configuration file with a **g**raphical text **edit**or (default **Notepad**). Now enter your server information, username, passwords and passes, home and guest channels, administrator accounts, etc. Take a minute to scroll down and see what settings there are to change.

### Twitch
If you want to connect to Twitch and have entered a Twitch server address (`irc.chat.twitch.tv`), at this point log into [`www.twitch.tv`](https://www.twitch.tv) in a browser with the account you want to connect as, then run the following.

```sh
kameloso.exe --set twitchbot.keygen
```

Then follow the on-screen instructions. If you have a bot account you want to use and you'd rather not log out your main account, simply use a private/incognito window.

### Done
```h
kameloso.exe
```

This will make the bot read the configuration file and connect to your server as you set it up to do.
