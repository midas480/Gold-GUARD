
# Gold-GUARD - DEVELOPMENT BRANCH
<img width="512" height="512" alt="preview" src="https://github.com/user-attachments/assets/3d15e71b-1cc9-46c6-8132-6676cb9db718" />


Heyo! I've made a ~~very complicated~~ simple server management mod for the hit game Trailmakers!
No no, don't worry, it's very simple to use, as it requires (almost) zero human attention to function. The mod does all of the boring stuff for you, so you can focus on actually playing the game.

<img width="379" height="204" alt="image" src="https://github.com/user-attachments/assets/28e3e0e7-2bda-4447-b35c-52f14f79dbe1" />
 
## What is it for?
Gold GUARD is a server management tool for anyone! Though it shines most in dogfighting servers due to its glitch detection and mech detection.
But I recommend it everywhere, Trailmakers still has its fair share of stability issues, and Gold GUARD aims to help you deal with them.
## What can it do?
A lot. Like, a lot a lot. To put it simply, it's made to combat server crashing, keep FPS high, and punish speed-glitching. I'll list everything the strongest version does below, for 16K and 8K versions check [the feature comparison](FeatureComp.md)

**Anti-speedglitch:** Detects and punishes suspicious acceleration and speeds.

**Mech detection:** Detects and destroys mechs.

**RC missile detection:** Helps prevent RC missile usage.

**Server protection:** Configurable limits for laggy blocks and build complexity.

**Automatic cleanup:** Removes abandoned structures to help keep servers running smoothly.

**Administration:** Player management, bans, whitelists, logs, and server privacy controls.

**Vehicle trading:** Allows players to trade vehicles. (currently VERY unstable)

**Vigilance:** Allows for detecting suspicious behaviour on certain players quicker.

**Safeguard:** Allows for removing players from detectors after being in the server for X minutes.

## GUI:

**Mode selection** - Switch between two modes; simple and advanced, to make configuration easy as pie

**Home** - (shockingly) The Home screen

**Rules** - Current rules of the server

**Quick actions** - List of players and their IDs, you can quickly kick, ban, whitelist, unwhitelist and freeze them here

**Settings** - The settings of the server. Detection configurations, server privacy settings, and much more

**Admin logs** - Logs kicks, bans, etc etc and lists who conducted them

**Credits** - Small credits section for the special thanks, server version and where I link my socials

<img width="247" height="398" alt="image" src="https://github.com/user-attachments/assets/198a2e4f-656e-4236-9ea0-ea97111ab202" />


-----

## Commands
Most server management features available through the GUI
can also be accessed through chat commands.

Commands listed below are for the 24 Karats version.

Some commands and features may not be available in lighter versions.
Check [Featurecomp.md](FeatureComp.md) for details.

#### Admin / Whitelisted only:

```/list``` / ```/players``` - lists all players active on the server, their team (left), and their player ID (right)

```/kick <player name / ID>``` kicks a player from the server

```/kickall``` - kicks all non-whitelisted players from the server. Supports ```/kickall ex <targets>``` and ```/kickall in <targets>```. where all targets after ```in``` are included even if whitelisted, and ```ex``` are excluded even if not whitelisted.
For example ```/kickall ex midas480``` would kick every non-whitelisted person in the server except Midas, and ```/kickall in Jesse``` would kick every non-whitelisted person in the server AND Jesse, even if she is whitelisted. These can also be combined like ```/kickall ex midas480 in Jesse```

```/privacy``` - toggles server privacy between public and private mode/ In private mode no new people can join, but existing players stay in the server. Default: OFF

```/afk``` - toggles the AFK kick, whether players will be disconnected after inactivity. Default: OFF

```/afk <minutes>``` - sets the time how long a player has to be inactive to be kicked. Default: 10

```/server``` - reports server status, connected players, and total builds

```/log``` / ```/adminlog``` - opens the admin action logs panel

```/whitelist <player name / ID>``` - grants GUARD admin privileges

```/unwhitelist <player name>``` - removes a player from the admin whitelist

```/speedcap <number>``` - sets the maximum allowed speed in km/h. Default: 1500

```/speedmode``` - toggles speed punishment mode between KILL and KICK. KILL destroys the build, KICK kicks the player. Default: KILL

```/sjt <number>``` - sets the Speed Jump Threshold (SJT), which is utilized to check suspicious acceleration patterns common in speedglitched vehicles. Or to put it simply "are you speedglitching?". Default: 35

```/mech``` - toggles unauthorized mech detection. Default: OFF

```/rc``` - toggles RC missile detection. Default: OFF

```/comp <number>``` - sets the build complexity limit. Default: 700

```/maxlag <MAX|MID|LOW|ULOW> <number>``` - Configures lag and explosive block limits. Full list of affected blocks: [LagBlocks.md](LagBlocks.md). Defaults: 12|30|45|60

```/maxlag enable``` - Enables the system. Default: ON

```/maxlag disable``` - Disables the system. Default: ON

```/preset <save|load|delete|list> [name]``` - manages server configuration presets

```/clean``` - cleans up structures of players not currently in build mode or occupying them. May also clean multipart structures!

```/kill <playername>``` / ```<playerID>``` - eliminates a player or destroys their vehicle

```/freeze <playername>``` / ```<playerID>``` - freezes a player in place and destroys their vehicle

```/unfreeze <playername> / <playerID>``` - unfreezes a frozen player

```/ban <playername>``` / ```<playerID>``` - permanently bans a player

```/unban <playername>``` - unbans a player from the ban list

```/cleandelay <minutes>``` - sets the timer interval for automatic structure clearing (0 to disable). Default: 5

```/safeguard``` - Toggles safeguard

```/safeguard <minutes>``` - Sets the time required for a player to enter safeguard mode. Default: 10

```/vigilance <playername>``` / ```playerID>``` - Toggles vigilance for this player

#### For everyone

```/gui``` / ```/guard``` - opens the Home GUI

```/rules``` - opens the server rules panel

More commands are coming soon! Suggest new features on here, or on my Discord @midas480!

-----
## Installation guide
1. Search for "Gold GUARD" on the Steam Workshop and choose your version (24 Karats has the most features, 8 Karats is the most resource-efficient. And don't get the ASSAY version unless you're okay with bugs, as that's the experimental one)
  - 24 Karats: The most features
  - 16 Karats: A good balance between resource efficiency and features
  - 8 Karats: Best resource efficiency, may lack critical features
2. enable the mod in "session" when hosting a server
   And you're all set!
Each version lists its included features in its Workshop description/ But they're also listed below:

## Version comparison

Not sure which version to download? Here's a quick comparison
of the three main Gold GUARD editions!

| Feature | 24 Karats | 16 Karats | 8 Karats |
|---|:---:|:---:|:---:|
| Vigilance | ✓ | ✗ | ✗ |
| Safeguard | ✓ | ✓ | ✓ |
| AFK kick | ✓ | ✓ | ✓ |
| Speedglitch detection | ✓ | ✓ | ✗ |
| Mech detection | ✓ | ✓ | ✗ |
| Boat / submarine detection | ✓ | ✓ | ✗ |
| RC missle detection | ✓ | ✓ | ✗ |
| Lag protection performance (detection speed) | Very fast | Fast | Slower |
| Player freezing (reposition speed) | Excellent | Excellent | Usable |
| Core administration commands (kick, ban, whitelist, etc.) | ✓ | ✓ | ✓ |
| Automatic cleanup | ✓ | ✓ | ✓ |
| Vehicle trading | ✓ | ✓ | ✓ |

Performance ratings are relative comparisons between versions/

For a [full feature comparison](FeatureComp.md), check out the detailed documentation!

Note that no 'server mod' or 'admin mod' is fully bulletproof. It can always be bypassed by the biggest losers who simply refuse to follow rules. Yes even BartholomewJamesthefourth2014's 'Xtreme undetectable unbypassable AC anticheat', can and will be bypassed.

## Note to people that want to contribute
Most of this mod is finished, but there's just one thing pissing me off: The trading system. It's very unreliable, sometimes it teleports you into the ground, or way too high up, or it clips your vehicle into the ground. This is something I could really use your help with.

for a full list of things i want to get done go to [the Devlist](Devlist.md)

-----
## Special thanks
#### Thank you to Jesse for making the logo for me
#### Thank you to Flashbulb for making their silly little Lego game
#### Thank you to the Trailmakers modding community for being awesome
#### Thank you to CW for being amazing cool sexy and awesomesauce

### lil note:
This is the first project in the Gold series thats been made available for everyone, and I'm really proud of it. I got a new mod in development as well that allows chatting between servers, so stay tuned for that ;)
I LOVE YOU ALL MWAHHH
