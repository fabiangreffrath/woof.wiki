Contents:
- [Windows](#windows)
    - [Installation](#installation)
    - [Game Data](#game-data)
    - [Config Directory](#config-directory)
    - [Using Soundfonts](#using-soundfonts)
- [macOS](#macos)
    - [Installation](#installation-1)
    - [Game Data](#game-data-1)
    - [Config Directory](#config-directory-1)
    - [Using Soundfonts](#using-soundfonts-1)
- [Linux](#linux)
    - [Installation](#installation-2)
    - [Game Data](#game-data-2)
    - [Config Directory](#config-directory-2)
    - [Using Soundfonts](#using-soundfonts-2)
- [Steam Deck](#steam-deck)
    - [Installation](#installation-3)
    - [Desktop Mode](#desktop-mode)
    - [Gaming Mode](#gaming-mode)
        - [Adding Woof! to Steam](#adding-woof-to-steam)
        - [Gyro Controls](#gyro-controls)
        - [Other Controllers](#other-controllers)
        - [Launch Options](#launch-options)

<br>
<br>
<br>

# Windows

## Installation

1. Go to [Releases](https://github.com/fabiangreffrath/woof/releases) and download `Woof-#.#.#-win64.zip`.
2. Extract the zip file to a directory.
3. Start the game with `woof.exe`.

## Game Data

An [IWAD](https://doomwiki.org/wiki/IWAD) file is required to play. These are typically named:
- `DOOM.WAD`
- `DOOM2.WAD`
- `PLUTONIA.WAD`
- `TNT.WAD`

IWADs are detected in the following locations:
- In the same directory as `woof.exe`.
- [Steam](https://store.steampowered.com/app/2280/DOOM__DOOM_II) and [GOG](https://www.gog.com/en/game/doom_doom_ii) installations of the Doom games.
- [Environment variables](https://doomwiki.org/wiki/Environment_variables) `DOOMWADDIR` and `DOOMWADPATH`.

Woof! launches Doom II by default. To launch other games, use the `-iwad` command line parameter. Example:
```
woof.exe -iwad DOOM.WAD
```

## Config Directory

- The config directory is the directory containing `woof.exe`.
- The data directories `autoload`, `savegames`, and `soundfonts` are in the same location.
- The config file is `woof.cfg`.

    [[/images/setup_windows.png]]

## Using Soundfonts

1. Copy soundfonts to the `soundfonts` directory.
2. Launch Woof! and change the `MIDI Player` option.

    [[/images/setup_soundfonts.png]]

<br>
<br>
<br>

# macOS

## Installation

macOS releases are not provided. However, Woof! is available through [Homebrew](https://brew.sh).
1. Install [Homebrew](https://brew.sh).
2. Install the [woof-doom](https://formulae.brew.sh/formula/woof-doom) package.
3. The `woof` executable is installed to:
    - Apple Silicon: `/opt/homebrew/Cellar/woof-doom/#.#.#/bin`
    - Intel Processor: `/usr/local/Cellar/woof-doom/#.#.#/bin`

## Game Data

An [IWAD](https://doomwiki.org/wiki/IWAD) file is required to play. These are typically named:
- `DOOM.WAD`
- `DOOM2.WAD`
- `PLUTONIA.WAD`
- `TNT.WAD`

Copy IWADs to the config directory at `$HOME/Library/Application\ Support/woof`.

Woof! launches Doom II by default. To launch other games, use the `-iwad` command line parameter. Example:
```
./woof -iwad DOOM.WAD
```

## Config Directory

- The config directory is `$HOME/Library/Application\ Support/woof`.
- The data directories `autoload`, `savegames`, and `soundfonts` are in the same location.
- The config file is `woof.cfg`.

    [[/images/setup_macos.png]]

## Using Soundfonts

1. Copy soundfonts to the `soundfonts` directory.
2. Launch Woof! and change the `MIDI Player` option.

    [[/images/setup_soundfonts.png]]

<br>
<br>
<br>

# Linux

## Installation

1. Go to [Releases](https://github.com/fabiangreffrath/woof/releases) and download `Woof-#.#.#-Linux.appimage`.
2. Rename the file to `woof.appimage` (or simply `woof`).
3. [Make it executable](https://discourse.appimage.org/t/how-to-run-an-appimage/80).

    [[/images/setup_linux_01.png]]

4. Start the game by double-clicking the file or typing `./woof.appimage` in a terminal.

## Game Data

An [IWAD](https://doomwiki.org/wiki/IWAD) file is required to play. These are typically named:
- `DOOM.WAD`
- `DOOM2.WAD`
- `PLUTONIA.WAD`
- `TNT.WAD`

IWADs are detected in the following locations:
- Current directory.
- Config directory at `$XDG_DATA_HOME/woof` or `$HOME/.local/share/woof`.
- [Steam](https://store.steampowered.com/app/2280/DOOM__DOOM_II) installations of the Doom games in `$HOME/.steam/root/steamapps/common`.
- [Environment variables](https://doomwiki.org/wiki/Environment_variables) `DOOMWADDIR` and `DOOMWADPATH`.

Additional IWAD locations:
```
$XDG_DATA_HOME/games/doom
$XDG_DATA_DIRS/games/doom
$XDG_DATA_DIRS/games/doom3bfg/base/wads
```

Which usually translate to:
```
$HOME/.local/share/games/doom
/usr/local/share/games/doom
/usr/share/games/doom
/usr/local/share/games/doom3bfg/base/wads
/usr/share/games/doom3bfg/base/wads
```

Woof! launches Doom II by default. To launch other games, use the `-iwad` command line parameter. Example:
```
./woof.appimage -iwad DOOM.WAD
```

## Config Directory

- The config directory is `$XDG_DATA_HOME/woof` or `$HOME/.local/share/woof`.
- The data directories `autoload`, `savegames`, and `soundfonts` are in the same location.
- The config file has the same file name as the AppImage. If the AppImage is named `woof.appimage`, then the config file is `woof.cfg`.

    [[/images/setup_linux_02.png]]

## Using Soundfonts

1. Copy soundfonts to one of the following locations:
    ```
    $XDG_DATA_HOME/woof/soundfonts
    $XDG_DATA_HOME/soundfonts
    ```
    Which usually translate to:
    ```
    $HOME/.local/share/woof/soundfonts
    $HOME/.local/share/soundfonts
    ```
2. Launch Woof! and change the `MIDI Player` option.

    [[/images/setup_soundfonts.png]]

<br>
<br>
<br>

# Steam Deck

## Installation

1. Switch to Desktop Mode:
    - Open the `Steam Menu` and select `Power`.

        [[/images/setup_steam_deck_01.png]]

    - Select `Switch to Desktop`.

        [[/images/setup_steam_deck_02.png]]

2. Follow the [Linux](#linux) section.
3. Continue to [Desktop Mode](#desktop-mode) or [Gaming Mode](#gaming-mode).

## Desktop Mode

1. Exit the Steam application. This allows Woof! to access the Steam Deck's controls natively.

    [[/images/setup_steam_deck_03.png]]

2. Launch Woof! and go to the `Gamepad` menu. The device should be `Steam Deck` with gyro options enabled.

    [[/images/setup_steam_deck_04.png]]

## Gaming Mode

### Adding Woof! to Steam

1. To play Woof! in Gaming Mode, first add it to Steam while in Desktop Mode:
    - Launch the Steam application.
    - Click `Add a Game` at the lower left corner of the window.
    - Click `Add a Non-Steam Game...`.

        [[/images/setup_steam_deck_05.png]]

    - Click `Browse...` and select `woof.appimage`.
    - Click `Add Selected Programs`.

2. A shortcut to `woof.appimage` will appear in the Steam library.
    - Right-click the shortcut and select `Properties...`.

        [[/images/setup_steam_deck_06.png]]

    - Edit the name and appearance to preference.

        [[/images/setup_steam_deck_07.png]]

3. Switch back to Gaming Mode:
    - Click the `Return to Gaming Mode` shortcut on the desktop.

        [[/images/setup_steam_deck_08.png]]

    - Wait for the Gaming Mode interface to appear.
    - Navigate to the Woof! entry.

        [[/images/setup_steam_deck_09.png]]

4. Launch Woof! and go to the `Gamepad` menu. The device should be `Steam Virtual Gamepad` with gyro options disabled.

    [[/images/setup_steam_deck_10.png]]

### Gyro Controls

1. To use the Steam Deck's gyro controls in Gaming Mode, open the controller settings and change `Gyro Behavior` to `Gyro To Mouse [Beta]`.

    [[/images/setup_steam_deck_11.png]]

2. For accurate gyro aiming:
    - Select the gear icon and set `Dots Per 360°` to `8192px`.
    - Return to Woof! and set `Mouse Turn Sensitivity` to `5`.

        [[/images/setup_steam_deck_12.png]]

### Other Controllers

When using other controllers, such as a DualSense or Switch Pro controller, configure the `Steam Input Override` to preference. Select `Disable Steam Input` to give Woof! direct access the controller. Otherwise, leave it at the default setting.

[[/images/setup_steam_deck_13.png]]

### Launch Options

Use the `Launch Options` box for command line parameters.

[[/images/setup_steam_deck_14.png]]
