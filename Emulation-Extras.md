Emulation is really cool, isn't it? Not only does it make a lot of classic games more accessible in the modern age, but it even lets you enhance them in really cool ways. This section is all about really interesting and cool ways to bring more life into these classics. We'll be going over a few topics and how to do them, and I wouldn't really recommend these for a newcomer. These are more for if you're already well familiar with playing games on emulator and want to spruce up some old favorites.

## Frontends

An emulator on its own can have a good UI, but often still look a little... boring. A lot of them simply show a list of your games as a series of files and leave it at that. Effective, but what if we want something a bit flashier? What if we want all of our games in one place rather than opening different programs to access a specific game? Well that's where I introduce you to the frontend! A software that aims to pull all of your games into one location for a more seamless experience. Many of them include metadata scrapers, allowing you to automatically download a game's box art, release info, and more from a few websites that gather this data. Many frontends are available on PC and mobile, and here I'll introduce you to a few favorites.

First... I'd like to introduce you to two different types of frontends.

**WIMP** - "Windows, Icons, Menus and a Pointer" are the bare minimum of what a frontend needs to be. It has all of your games in one place, you can select which one to play, and that's it. Nothing flashy, just convenience.

**HTPC** - "Home Theater PC" these frontends have a lot more going on visually. Usually with a lot of theme customization, and menus intended to be navigated with a controller. These will look great on a TV screen!

Both will achieve exactly what you're aiming for, it's just down to whether you prefer form or function. I'll try and highlight popular examples of both so you can easily choose your new favorite.

### PC: 

* ⭐ [EmulationStation](https://www.es-de.org/#Download) (HTPC)

A long running frontend originally intended to be used for turning mini PCs (e.g. Raspberry Pi) into a dedicated emulation device, the desktop port stands as a great trustworthy frontend with lots of theme customization options and an automatic metadata scraper.

* ⭐ [Playnite](https://playnite.link/) (HTPC, WIMP)

A frontend with a standard WIMP interface, but also has an optional HTPC interface. Not as customizable as ES-DE but a good choice if you want a simpler option. Even supports adding games from various PC launchers like Steam, Epic, and Gog.

* [LaunchBox](https://www.launchbox-app.com/) (HTPC*, WIMP)

Another solid functional frontend with a build in metadata scraper and a custom database by the Launchbox team. The downside is that the HTPC mode is exclusive to the premium version, costing $75 USD.

### Mobile:

* ⭐ [EmulationStation](https://es-de.org/)

EmulationStation features an Android port with much of the same functionality.

* ⭐ [CocoonFE](https://github.com/inssekt/CocoonFE)

An up and coming fronted optimized for dual screen handhelds. Features a built in metadata scraper, easy custom theme making, Discord integration, and RetroAchievements support.



## [RetroAchievements](https://retroachievements.org/)

Do you enjoy the challenge of hunting for achievements on your favorite modern games? Do you wish you could go for that platinum on your favorite retro titles as well? RetroAchievements heard your desires and delivers! This website gathers community made achievements that will automatically unlock and award points on your profile. Just register your account and link it to a supported emulator! You can even enable "hardcore mode" on emulators to disable features like save states, rewind, and cheating to get awarded with bonus points. Here I link emulators with RetroAchievements support.

* [Retroarch](https://www.retroarch.com/) - NES, SNES, GB, GBC, GBA, DS, Genesis/Mega Drive, PS1, PSP, and a ton more.

See Retroarch page for more details.

* [PCSX2](https://pcsx2.net/) - PS2

* [Duckstation](https://duckstation.org/) - PS1

* [PPSSPP](https://www.ppsspp.org/) - PSP

* [Dolphin](https://dolphin-emu.org/) - Gamecube (Wii support for RA is not available yet)

* [Flycast](https://github.com/flyinghead/flycast) - Dreamcast, Naomi (Arcade)


## Online Multiplayer

Emulation has even made multiplayer so much more accessible for many classic games! Sure local multiplayer emulation will be a given for any emulator, but what if you have a friend who lives on the other side of the world? Well there's a few different solutions available to try!

### Game Streaming.

* ⭐ [Parsec](https://parsec.app/)

The ideal solution for streaming games to do local multiplayer. I've tested this software across many games and many emulators, with several friends that live around the world and it's been consistently a solid experience. Even supports connecting groups of players to one host, although that's when it can get finnicky.

* [Steam Remote Play](https://store.steampowered.com/remoteplay#together)

Unfortunately not as versatile as Parsec, as it only works for Steam games. I've had decent results using it with someone in the same country, but a mixed bag otherwise. Stick to Parsec unless you really want to play something Retroarch together but don't want to install extra software.

### Netplay

Many great emulators will feature built in netplay support allowing you to connect with other users. It's not perfect and desyncs can happen, but they can be pretty impressive as well. Often they might require the use of a software like [Hamachi](https://www.vpn.net/) or manually port forwarding. But some will allow users to connect to a server hosted by the emulator developers (or dedicated fans). I'll be sure to alert accordingly. Personally I would recommend sticking to a Parsec setup as it will be easier and more consistent. But built in netplay is helpful for handheld systems where both users are intended to see different things (e.g. Advance Wars, Pokemon). 

* [RetroArch](https://www.retroarch.com/) - Official servers available 
Only supports netplay on NES, SNES, Game Boy, Game Boy Color, Master System, Genesis/Mega Drive, and a few others.
Gameboy Advance support does exist on the gpSP core with caveats. In most cases it can only emulate the [Wireless Adapter](https://en.wikipedia.org/wiki/Game_Boy_Advance_Wireless_Adapter) which is a fraction of GBA games with multiplayer. It can emulate the Link Cable for only a couple games. (Pokemon, and Advance Wars, pretty much.)

* [Project 64 Netplay](https://emulation.gametechwiki.com/index.php/Project64_Netplay) - Official servers available
A fork of the classic Project 64 emulator with netplay support. Used by the Mario Party and Mario Golf netplay communities. 

* [Dolphin](https://wiki.dolphin-emu.org/index.php?title=Netplay_Guide) - Port forwarding required
Mixed bag usually, especially with motion control reliant games. Works on both Gamecube and Wii, Triforce support is in the works.

* [Azahar](https://azahar-emu.org/) - Official servers available
Emulates the 3DS's local connection multiplayer. Tested with Animal Crossing New Leaf with a user across the Atlantic and found no issues.

* [Flycast Dojo](https://github.com/blueminder/flycast-dojo) - Official servers available
Dreamcast netplay with a few robust options. Also used in Fightcade, see below.

* [Duckstation Netplay fork](https://github.com/HeatXD/duckstation-netplay) - ?
Playstation 1 netplay. Also used in Arkadyzja, see below.

Now those are more general netplay that will work for most cases, but there are a few specialized forks of emulators and other software meant for netplaying specific games.

* [Slippi](https://slippi.gg/)

A Dolphin fork specialized for netplaying Super Smash Bros. Melee with rollback netcode, matchmaking, and replays.

* [Fightcade](https://www.fightcade.com/)

A frontend bundling together several emulators with the purpose of playing classic fighting games online through netplay. Many arcade games running in FinalBurn Neo and Flycast. Also supports NES, SNES, and Genesis. It's intended for play with fighting games but technically works for just about any game on these platforms.

* [Arkadyzja](https://arkadyzja.honmaru.pl/)

A frontent similar to Fightcade but built for Duckstation and Flycast.

### Server Revivals

I mentioned a ton of solutions for bringing the local multiplayer experience online, but what if a game already had online multiplayer? Technically we saw online multiplayer for video games as early as the [fourth generation of consoles](https://en.wikipedia.org/wiki/XBAND) but it wasn't really popularized until the sixth or seventh generations with services like Nintendo Wi-Fi Connection, Xbox Live, and Playstation Network. We have seen emulators with the capability of connecting to official servers (Cemu used to have an option to connect to Nintendo's official Wii U servers) but with the warning there was a high risk of getting banned. However, what about when these servers eventually shut down for one reason or another? Well thankfully fans have taken on the challenge of reviving the servers for their favorite games, and these are a few projects worth looking into.

* [Wiimfii](https://wiimmfi.de/) ([supported games](https://wiimmfi.de/stat?m=25)) - Wii and DS
A service aiming to revive the Nintendo Wi-fi Connection servers. Most popular games (Pokemon, Mario Kart) fully work, but many niche games also work again. 

You can connect for DS games using MelonDS by following [this guide](https://melonds.kuribo64.net/board/thread.php?id=285) but can be an unstable experience due to the DS requiring little to no latency.

You can connect for Wii games using Dolphin by following [this guide](https://wiimmfi.de/patcher/dolphin). Note that this will require you to dump the NAND from an actual Wii or Wii U.

* [Pretendo Network](https://pretendo.network/) ([supported games](https://pretendo.network/progress)) - Wii U and 3DS

A service aiming to revive the Nintendo Network servers. Only a small fraction of games will work, games listed as fully playable include Ironfall Invasion and Kid Icarus Uprising. However they do also have Mario Kart 8, Mario Kart 7, Super Mario Maker, Splatoon, and several others playable.

You can connect for Wii U games using Cemu by following [this guide](https://pretendo.network/docs/install/cemu). Note that dumping account data made on a real Wii U is required.

No 3DS emulators currently support connecting to Pretendo Network.

* [Level256](https://level256.mods.jp/) ([supported games](https://level256.mods.jp/progress)) - 3DS

A service aiming to revive Nintendo Network servers for 3DS games. Currently has all Yo-kai Watch games fully functional, as well as Animal Crossing New Leaf and Monster Hunter XX. 

No 3DS emulators currently support connecting to Level256.

* [RPCN](https://wiki.rpcs3.net/index.php?title=Help:Netplay) ([compatibility](https://wiki.rpcs3.net/index.php?title=RPCN_Compatibility_List)) - PS3

A service built into RPCS3 allowing p2p online multiplayer to work.

* [LBP Beacon](https://www.lbpunion.com/) - PS3, PSVita

A server aiming to revive online for LittleBigPlanet 2 and LittleBigPlanet PSVita.

You can connect for LittleBigPlanet 2 using RPCS3 by following [this guide](https://www.lbpunion.com/post/how-to-play-littlebigplanet-online-with-rpcs3-patching-guide/). Note that you can play with friends and explore and upload custom levels. Playing with randoms is not supported due to the game's security vulnerabilities, this includes Dive In.

* [dreamcast live](https://dreamcastlive.net/) ([supported games](https://dreamcastlive.net/games/)) - Dreamcast

A service built into Flycast aiming to revive the Dreamcast online servers.


## Improvement Hacks
