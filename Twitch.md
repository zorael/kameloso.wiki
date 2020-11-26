Most of the bot's features will work on Twitch. The **Automode** plugin is an exception (as modes are not really applicable on Twitch), and it will auto-disable itself appropriately.

That said, in many ways Twitch chat does not behave as a full IRC server. Most common IRC commands go unrecognised. Joins and parts are not always advertised. You can also only join channels for which a corresponding Twitch user account exists.

See [this Twitch help page on moderation](https://help.twitch.tv/customer/en/portal/articles/659095-twitch-chat-and-moderation-commands) and [this page on harassment](https://help.twitch.tv/customer/portal/articles/2329145-how-to-manage-harassment-in-chat) for available moderator commands to send as normal channel `PRIVMSG` messages.

Note: dot "`.`" and slash "`/`" **prefixes** will not work on Twitch, as they conflict with Twitch's own commands.

## Connecting

To connect you must supply an [OAuth token](https://en.wikipedia.org/wiki/OAuth) **pass** (not password). These authorisation tokens are unique to your user, *paired* with an application. As such, you need a new one for each and every program you want to access Twitch with, this one being no exception.

Run the bot with `--set twitchbot.keygen` to start the captive process of generating one. It will open a browser window, in which you are asked to log onto Twitch *on Twitch's own servers*. Verify this by checking the page address; it should end with `twitch.tv`, with the little lock symbol showing the connection is secure.

> Note: At no point is the bot privy to your login credentials! The logging-in is wholly done on Twitch's own servers, and no information is sent to any third parties. The code that deals with this is open for audit; [`onCAPImpl` in `plugins/twitchbot/api.d`](source/kameloso/plugins/twitchbot/api.d)

After entering your login and password and clicking `Authorize`, you will be redirected to an empty "this site can't be reached" page. Copy the URL address of it and paste it into the terminal, when asked. It will parse the address, extract your authorisation token, and offer to save it to your `kameloso.conf` configuration file.

If you prefer to generate the token manually, here is the URL you need to follow. The only thing the generation process does is open it for you, and help with saving the end key to disk.

```
https://id.twitch.tv/oauth2/authorize?response_type=token&client_id=tjyryd2ojnqr8a51ml19kn1yi2n0v1&redirect_uri=http://localhost&scope=bits:read+channel:edit:commercial+channel:read:subscriptions+user:edit+user:edit:broadcast+channel_editor+user_blocks_edit+user_blocks_read+user_follows_edit+channel:moderate+chat:edit+chat:read+whispers:edit+whispers:read
```

## Example configuration

The Twitch SSL port is **6697** (or **443**).

```ini
[IRCClient]
nickname            yourtwitchaccount
user                ignored
realName            likewise

[IRCBot]
#account
#password
pass                oauth:personalaccesstokengoeshere
admins              otheraccount
homeChannels        #yourtwitchaccount,#otheraccount
guestChannels       #streamer1,#streamer2,#streamer3

[IRCServer]
address             irc.chat.twitch.tv
port                443
```

## Streamer assistant bot

There is a basic streamer assistant bot plugin but it is opt-in during compilation; build the `twitch` configuration to compile it. Even if built it can be disabled in the configuration file under the `[TwitchBot]` section. If the section doesn't exist, regenerate the file after having compiled with the bot included. (It will not show up when generating the file if the plugin is not compiled in.)

Much but not all of the bot can be used on Twitch servers. Notably there is no point having the Automodes plugin enabled, as modes are not really set in such a way there.

**Please make the bot a moderator to prevent its messages from being as aggressively rate-limited.**

### Example use

```
kameloso joined #streamer123

        Bob | !uptime
   kameloso | Streamer123 is currently not streaming.
Streamer123 | !start
   kameloso | Broadcast start registered!
        Bob | !uptime
   kameloso | Streamer123 has been live for 32 minutes and 13 secs.
Streamer123 | !stop
   kameloso | Broadcast ended. Streamer123 streamed for 1 hour, 42 minutes and 33 secs.
        Bob | !uptime
   kameloso | Streamer123 is currently not streaming.

(...assuming the Oneliner plugin is enabled and a prefix of '!'...)
        Bob | !commands
   kameloso | There are no commands available right now.
Streamer123 | !oneliner add asdf I thought what I'd do was, I'd pretend I was one of those deaf-mutes.
   kameloso | Oneliner !asdf added.
Streamer123 | !oneliner add youtube Check out the replays on YouTube! https://www.youtube.com/user/Streamer123
   kameloso | Oneliner !youtube added.
Streamer123 | !oneliner add vods https://twitch.tv/Streamer123/videos
   kameloso | Oneliner !vods added.
Streamer123 | !oneliner add github Build your own kameloso! See https://github.com/zorael/kameloso
   kameloso | Oneliner !github added.
        Bob | !commands
   kameloso | Available commands: !asdf, !github, !vods, !youtube

        Bob | !youtube
   kameloso | Check out the replays on YouTube! https://www.youtube.com/user/Streamer123
        Bob | !vods
   kameloso | https://twitch.tv/Streamer123/videos
        Bob | !github
   kameloso | Build your own kameloso! See https://github.com/zorael/kameloso
Streamer123 | !oneliner del vods
   kameloso | Oneliner !vods removed.
Streamer123 | !oneliner del github
   kameloso | Oneliner !github removed.
        Bob | !vods
        Bob | !github
        Bob | !commands
   kameloso | Available commands: !asdf, !youtube

(...assuming the Votes plugin is enabled and a prefix of '!'...)
Streamer123 | !poll 60 snik snek
   kameloso | Voting commenced! Please place your vote for one of: snik, snek (60 seconds)
        Bob | snik
      Alice | snek
        Eve | snek
   kameloso | Voting complete, results:
   kameloso | snik : 1 vote (33.3%)
   kameloso | snek : 2 votes (66.6%)

Streamer123 | !disable
   kameloso | Streamer bot disabled.
        Bob | !commands
        Bob | !asdf
        Bob | !uptime
        Bob | !enable
Streamer123 | !enable
   kameloso | Streamer bot enabled!
        Bob | !uptime
   kameloso | Streamer123 is currently not streaming.

Streamer123 | !phrase ban I thought what I'd do was, I'd pretend I was one of those deaf-mutes
   kameloso | New phrase ban added.
Streamer123 | !phrase ban LUL
   kameloso | New phrase ban added.
        Bob | LUL LUL LUL
              -- message has been deleted --
        Bob | <timed out, 60 seconds>
Streamer123 | !phrase list
   kameloso | Currently banned phrases (1-2 of 2)
   kameloso | 1: I thought what I'd do was, I'd pretend I was one of those deaf-mutes
   kameloso | 2: LUL
Streamer123 | !phrase unban 2
   kameloso | 1/2 phrase bans removed.

Streamer123 | !timer add 100 300 0 Check out $streamer's build at https://some.url.com/asdf!
   kameloso | Timer added.
Streamer123 | !timer add 100 300 150 New VODs are up! https://youtube.com/streamer123
   kameloso | Timer added.
Streamer123 | !timer add 0 600 0 Join our community at https://discord.gg/高所恐怖症!
   kameloso | Timer added.
Streamer123 | !timer del 2
   kameloso | 1/3 timers removed.

        Bob | https://youtu.be/2kr7KDCsIws
              -- message has been deleted --
   kameloso | @Bob, stop posting links.
        Bob | <timed out, 60 seconds>
Streamer123 | !permit Bob
   kameloso | @Bob; you are now permitted to post a link for 60 seconds.
        Bob | https://youtu.be/2kr7KDCsIws
Streamer123 | !whitelist add Alice
   kameloso | whitelisted Alice.
      Alice | https://youtu.be/2kr7KDCsIws
              -- link allowed --

Streamer123 | !counter add deaths
   kameloso | Counter deaths added! Access it with !deaths.
Streamer123 | !deaths+
   kameloso | deaths +1! Current count: 1
Streamer123 | !deaths+
   kameloso | deaths +1! Current count: 2
Streamer123 | !deaths
   kameloso | Current deaths count: 2
Streamer123 | !deaths=0
   kameloso | deaths count assigned to 0!

        Bob | !followage
   kameloso | You have been a follower for 31 weeks, 4 hours and 22 minutes, since September 2019.
        Bob | !followage alice
   kameloso | Alice has been a follower for 1 week, 1 hour and 1 minute, since April 2019.

      Alice | !so ray
   kameloso | Shoutout to Ray! Visit them at https://twitch.tv/*****! (last seen streaming Persona 5 Royal)

Streamer123 | !stopwatch start
   kameloso | Stopwatch started!
Streamer123 | !stopwatch
   kameloso | Elapsed time: 18 mins 42 secs
Streamer123 | !stopwatch stop
   kameloso | Stopwatch stopped after 48 minutes 10 secs.
```

Feedback and ideas welcome.

## Limitations

Certain events are not advertised over IRC and instead require [webhooks](https://dev.twitch.tv/docs/api/webhooks-guide) to detect. These sadly include follows, and likely stream starts (which is why broadcasters are required to call `!start` manually).

Webhooks require running a local HTTP server and some way of receiving traffic to it through a firewall. It is arguably out of scope for a generic IRC bot like kameloso. Contributions are certainly welcome and will likely be accepted, but without such it remains low priority.