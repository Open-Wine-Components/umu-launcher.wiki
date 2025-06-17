## Frequently asked questions (FAQ)
### How do I run more than one game in the same wine prefix?
By default, umu-launcher sets the Proton verb `waitforexitandrun` when launching games, which will cause the current process to wait until an active wineserver process has exited. To run more than one game in the same prefix, you must disable this behavior for subsequent games by setting either `PROTON_VERB=runinprefix` or `PROTON_VERB=run`. 

Also, it's important that the Proton or wine configuration for each _nth_ game is **equivalent** except for the `PROTON_VERB` environment variable. Otherwise, unexpected behavior may occur. For example:

> GAMEID=0 umu-run foo

> GAMEID=0 PROTON_VERB=runinprefix umu-run foo

However, launching the second game with fsync disabled would be invalid:
> GAMEID=0 umu-run foo

> GAMEID=0 PROTON_VERB=runinprefix PROTON_NO_FSYNC=1 umu-run foo

### How do I use a Proton that is installed in a system path?

To use a Proton build installed in a system path, explicitly set the path in `PROTONPATH`. For example:

> GAMEID=0 PROTONPATH=/usr/share/steam/compatibilitytools.d/proton-ge-custom-bin umu-run foo

umu-launcher **only** searches `$HOME/.local/share/Steam/compatibilitytools.d` for UMU-Proton or GE-Proton builds when configured to use the latest Proton build. See the [documentation](https://github.com/Open-Wine-Components/umu-launcher/blob/main/docs/umu.1.scd#examples) for an example on how to do this.

Proton is compiled and is designed to execute in a runtime environment, and the reason umu-launcher does not search system paths is because compatibility tools there may not all be compiled against the [Steam Linux Runtime](https://gitlab.steamos.cloud/steamrt/steam-runtime-tools/-/blob/main/docs/container-runtime.md?ref_type=heads). Since the goal of this project is for users to run their games through Proton just as it were launched from Steam, using Proton builds that were compiled outside the SLR would be against the project's goals.

### How do I make more files available to the Steam Runtime container?

By default, `pressure-vessel` exposes the entirety of the user's home directory and environment variables defined in the [compatibility tools interface](https://gitlab.steamos.cloud/steamrt/steam-runtime-tools/-/blob/main/docs/steam-compat-tool-interface.md#environment), while only a [subset of the host's filesystem paths to its container](https://gitlab.steamos.cloud/steamrt/steam-runtime-tools/-/blob/main/docs/slr-for-game-developers.md#access-to-filesystems).

To make more files available to the Steam Runtime container, set `STEAM_COMPAT_LIBRARY_PATHS` with a value or colon-delimited values of _absolute_ filesystem paths.

> GAMEID=0 STEAM_COMPAT_LIBRARY_PATHS="/foo:/bar" umu-run baz

Alternatively, setting either`PRESSURE_VESSEL_FILESYSTEMS_RO` or `PRESSURE_VESSEL_FILESYSTEMS_RW` are also valid.

### Why am I not able to see my game when using my launcher from Steam mode (Gaming mode)?

Currently, to launch your game in Steam mode, umu-launcher depends on the Proton verb `waitforexitandrun` and the [app ID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) that Steam assigned for the non-Steam game. Currently, umu-launcher gets the Steam app ID from Steam's Shader Pre-Caching environment variables, namely: 
* `STEAM_COMPAT_TRANSCODED_MEDIA_PATH`
* `STEAM_COMPAT_MEDIA_PATH`
* `STEAM_FOSSILIZE_DUMP_PATH`
* `DXVK_STATE_CACHE_PATH`

For the latter, simply ensure that Shader Pre-Caching is enabled in Steam. Otherwise, since [umu-launcher@8ed817f](https://github.com/Open-Wine-Components/umu-launcher/commit/8ed817f83a49eefadee7c8af9e59b01d24f4317c), the non-Steam game's app ID will attempted to be derived from the ```SteamGameId``` environment variable. If neither conditions are met, umu-launcher will not be able to show the game window and you will continue to see a window with Steam's spinner.

The problem of not being able to see the game's window is [currently an upstream issue](https://github.com/ValveSoftware/gamescope/issues/1341) in gamescope that only affects Flatpak applications in Steam mode as one can find that this issue will not exist when launching the game from the desktop environment instead. The exact cause is still not clear as it involves Flatpak, gamescope, Steam, and pressure-vessel. Nonetheless, the fix for this is to bring the window to the foreground just as Steam or gamescope would for Steam games. It does this by reimplementing Steam mode window management, by acquiring the non-Steam game's (e.g., Lutris, Heroic Games Launcher, etc.) app ID then changing the values of the relevant gamescope X11 atoms to what they should be at launch.

Until this issue is properly addressed upstream or when clients do not depend on Steam for overlays and controller support, the aforementioned conditions will be requirements for bringing a game’s window to the foreground.