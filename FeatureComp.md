# Gold GUARD Version comparison

- ✅ = Supported (Available in this version)

- ❌ = Not supported (Unavailable in this version)

- ❔ = Being tested or reworked (Might function in this version)

- ➖ = Currently broken (Implemented, but not functional. Intended to be fixed.)

- ⚪ = Not implemented and being worked on. Intended to be implemented.

The GUI? column indicates whether the corresponding feature
is accessible through the GUI.

For the GUI? column:
- ✅ = Available and functional in the GUI
- ❌ = Not available in the GUI
- ➖ = Available in the GUI, but currently broken
- ❔ = Currently experimental; only available in ASSAY.
ASSAY is an experimental build. Features marked as supported may still behave unexpectedly, and functionality is subject to change.

If a feature is not supported in a particular version,
its associated command(s) are not supported either.

## GUI simple mode hides (does NOT remove) the following settings:

Dynamic cleaning**

Admin logs

Maxlag / lagdetection settings

Boat detection settings


** Currently reworking this being hidden
## Detection and server protection

| Feature | 24 Karats | 16 Karats | 8 Karats | ASSAY | GUI? |
|---|:---:|:---:|:---:|:---:|:---:|
| Speed Jump Threshold (SJT) / Acceleration detection | ✅ | ✅ | ❌ | ✅ | ✅ |
| Speed-cap enforcement | ✅ | ✅ | ✅ | ✅ | ✅ |
| Mech detection | ✅ | ✅ | ❌ | ✅ | ✅ |
| Boat / Submarine detection** | ✅ | ✅ | ❌ | ✅ | ✅ |
| RC detection | ✅ | ✅ | ❌ | ✅ | ✅ |
| Lag protection scanning frequency* | Fastest scanning | Fast scanning | Slower scanning | Fastest scanning | ✅ |
| Vigilance | ✅ | ❌ | ❌ | ✅ | ✅ |
| Safeguard | ✅ | ✅ | ✅ | ✅ | ✅ |

***A higher scanning frequency means potentially problematic
blocks are checked more frequently and can therefore be
detected sooner.

**** Currently unavailable via commands, will be patched soon

## Player moderation

| Feature | 24 Karats | 16 Karats | 8 Karats | ASSAY | GUI? |
|---|:---:|:---:|:---:|:---:|:---:|
| Player kicking | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kickall | ✅ | ✅ | ✅ | ✅ | ✅***** |
| Player banning / unbanning | ✅ | ✅ | ✅ | ✅ | ✅ |
| Player whitelisting / unwhitelisting | ✅ | ✅ | ✅ | ✅ | ✅ |
| Player freezing / unfreezing| Very fast repositioning | Very fast repositioning | Slow repositioning | Very fast repositioning | ✅ |
| Player listing | ✅ | ✅ | ✅ | ✅ | ✅ |
| AFK kicking | ✅ | ✅ | ✅ | ✅ | ✅ |

Player freezing works by recording the player's current
position and repeatedly teleporting them back to it.

The faster the repositioning, the more frequently the
player is teleported back to their recorded position.

***** Arguments used in commands like ```in``` or `ex` are not supported; you can only kick all non admins

## General server management

| Feature | 24 Karats | 16 Karats | 8 Karats | ASSAY | GUI? |
|---|:---:|:---:|:---:|:---:|:---:|
| Admin logs | ✅ | ✅ | ✅ | ✅ | ✅ |
| Server status | ✅ | ✅ | ✅ | ✅ | ✅ |
| Server privacy | ✅ | ✅ | ✅ | ✅ | ✅ |
| Build complexity limit | ✅ | ✅ | ✅ | ✅ | ✅ |
| Automatic structure cleanup | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manual structure cleanup | ✅ | ✅ | ✅ | ✅ | ✅ |
| Settings presets | ✅ | ✅ | ✅ | ✅ | ✅ |

⚠️ Putting the build complexity limit too high may cause lag, especially when using the 24K version or on servers with lots of other mods.

Feel free to ignore this warning if you have a beefy PC.

## Other

| Feature | 24 Karats | 16 Karats | 8 Karats | ASSAY | GUI? |
|---|:---:|:---:|:---:|:---:|:---:|
| Server rules | ✅ | ✅ | ✅ | ✅ | ✅ |
| Vehicle trading | ⚪ | ⚪ | ⚪ | ❔ | ⚪ |

## Which version should I choose❔

- **24 Karats:** Recommended for servers that want the
  full Gold GUARD experience.

- **16 Karats:** A good middle ground between features
  and resource consumption.

- **8 Karats:** For servers prioritizing resource efficiency
  over advanced detection features, or if you're running a lot of other mods.

- **ASSAY:** For people interested in testing experimental
  features and helping with development. (Please you're my hero)
