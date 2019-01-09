The bot parts, the utility parts and the IRC parts are *largely* decoupled from each other. If you want to use them in your own project, feel free to just copy them.

The files needed for IRC parsing are:
* [`irc/defs.d`](/zorael/kameloso/blob/master/source/kameloso/irc/defs.d)
* [`irc/parsing.d`](/zorael/kameloso/blob/master/source/kameloso/irc/parsing.d)
* [`irc/common.d`](/zorael/kameloso/blob/master/source/kameloso/irc/common.d)
* [`string.d`](/zorael/kameloso/blob/master/source/kameloso/string.d)
* [`conv.d`](/zorael/kameloso/blob/master/source/kameloso/conv.d)
* [`meld.d`](/zorael/kameloso/blob/master/source/kameloso/meld.d)
* [`traits.d`](/zorael/kameloso/blob/master/source/kameloso/traits.d)
* [`uda.d`](/zorael/kameloso/blob/master/source/kameloso/uda.d)

The reliance on `meld.d` can be removed if you opt out of the ability to connect to different servers, instead deciding on only one.

Regardless, most functions are templated and will as such only be instantiated if they're actually used.