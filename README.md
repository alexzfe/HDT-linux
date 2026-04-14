# Hearthstone Deck Tracker on Linux

Running [HDT](https://github.com/hearthsim/hearthstone-deck-tracker) on Linux alongside Hearthstone via Steam + Proton.

## The Problem

HDT is a C#/.NET/WPF Windows application. When added as a non-Steam game, Steam launches it with `proton waitforexitandrun` in its **own Proton prefix** (isolated Wine environment). Hearthstone runs in a separate prefix. This means:

- HDT can't see the Hearthstone process (different wineservers)
- HDT can't read `Power.log` (different virtual filesystems)
- HDT can't overlay on the Hearthstone window

Even when you force HDT into Hearthstone's prefix via `STEAM_COMPAT_DATA_PATH`, Steam's `waitforexitandrun` mode conflicts with the already-running wineserver and HDT silently fails to start.

## The Solution

Launch HDT with `proton run` (not `waitforexitandrun`) targeting Hearthstone's Proton prefix. This connects HDT to Hearthstone's existing wineserver so they share the same Wine environment.

### Setup

Three things need to be in place:

#### 1. `log.config`

HDT reads Hearthstone's `Power.log` to track game state. Hearthstone only generates this file if `log.config` exists. HDT creates one automatically, but it writes it to the wrong prefix when launched separately.

Copy or create this file at:
```
~/.steam/steam/steamapps/compatdata/<HS_PREFIX_ID>/pfx/drive_c/users/steamuser/AppData/Local/Blizzard/Hearthstone/log.config
```

Contents:
```ini
[Achievements]
LogLevel=1
FilePrinting=True
ConsolePrinting=False
ScreenPrinting=False
Verbose=False
[Arena]
LogLevel=1
FilePrinting=True
ConsolePrinting=False
ScreenPrinting=False
Verbose=False
[FullScreenFX]
LogLevel=1
FilePrinting=True
ConsolePrinting=False
ScreenPrinting=False
Verbose=False
[LoadingScreen]
LogLevel=1
FilePrinting=True
ConsolePrinting=False
ScreenPrinting=False
Verbose=False
[Power]
LogLevel=1
FilePrinting=True
ConsolePrinting=False
ScreenPrinting=False
Verbose=True
```

Hearthstone must be restarted after adding this file.

#### 2. HDT config data

HDT stores its configuration in `AppData/Roaming/HearthstoneDeckTracker/` inside the Wine prefix. If HDT previously ran in its own prefix, copy that directory into Hearthstone's prefix:

```bash
cp -r ~/.steam/steam/steamapps/compatdata/<HDT_PREFIX_ID>/pfx/drive_c/users/steamuser/AppData/Roaming/HearthstoneDeckTracker \
      ~/.steam/steam/steamapps/compatdata/<HS_PREFIX_ID>/pfx/drive_c/users/steamuser/AppData/Roaming/
```

#### 3. Launch script

```bash
#!/bin/bash
export STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam"
export STEAM_COMPAT_DATA_PATH="$HOME/.steam/steam/steamapps/compatdata/<HS_PREFIX_ID>"
export WINEPREFIX="$HOME/.steam/steam/steamapps/compatdata/<HS_PREFIX_ID>/pfx"
export SteamAppId=<HS_PREFIX_ID>

PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
HDT_EXE="/path/to/Hearthstone Deck Tracker/Hearthstone Deck Tracker.exe"

exec "$PROTON" run "$HDT_EXE" "$@"
```

Replace `<HS_PREFIX_ID>` with Hearthstone's Steam compatdata ID (the non-Steam game AppId).

### Desktop integration

Create `~/.local/share/applications/hearthstone-deck-tracker.desktop`:

```ini
[Desktop Entry]
Name=Hearthstone Deck Tracker
Comment=Deck tracker overlay for Hearthstone
Exec=/path/to/launch-hdt.sh
Icon=/path/to/hdt-icon.png
Type=Application
Categories=Game;
Terminal=false
```

Then run `update-desktop-database ~/.local/share/applications/`.

## Usage

1. Launch Hearthstone via Steam (through Battle.net)
2. Once Hearthstone is running, launch HDT from the app launcher or the script
3. HDT detects the Hearthstone process and starts reading `Power.log`
4. Start a game and card tracking begins

## Why `proton run` vs `waitforexitandrun`

Steam uses `proton waitforexitandrun` for non-Steam games. After launching the exe, this mode calls `wineserver -w` to wait for the wineserver to shut down. When Hearthstone already owns the wineserver for that prefix, this causes HDT to silently fail to start.

`proton run` simply launches the exe into the existing wineserver and returns, which is exactly what we need for a secondary app sharing a prefix.

## Finding your prefix ID

Hearthstone's prefix ID is the directory name under `~/.steam/steam/steamapps/compatdata/` that contains the Hearthstone installation. Find it with:

```bash
for dir in ~/.steam/steam/steamapps/compatdata/*/; do
  if find "$dir" -maxdepth 5 -name "Hearthstone.exe" 2>/dev/null | grep -q .; then
    echo "$(basename "$dir")"
  fi
done
```
