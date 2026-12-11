# Keizer

Windows installers and update files for Keizer (called LGB Companion before 2.5.0), the
Let's Game Boys Discord server's companion app.

## Install

1. Open **Releases** on the right of this page (or the
   [latest release](https://github.com/letzbefr4nk/lgb-companion-releases/releases/latest)) and
   download `lgb-companion-<version>-setup.exe` under **Assets**. The "Source code" files
   aren't the app. Pick the release marked **Latest**; ones marked **Pre-release** are beta
   versions for Beta testers.
2. Run it. It installs for your Windows user only and doesn't need admin rights.
3. **Windows SmartScreen** may say "Windows protected your PC", because the app isn't
   code-signed yet. Click **More info**, then **Run anyway**. Only do this for a file you
   downloaded from the link above.

Needs Windows 10 or 11 (64-bit).

## Updates

The app checks for updates by itself and installs them when you choose (Settings > General >
App updates). After an update, a short note shows what changed; every version's notes are in
Settings > What's new.

**Coming from 1.x?** Version 2.0 is rebuilt on a new base, so 1.x can't update to it by itself. Uninstall LGB Companion first (Windows Settings > Apps > Installed apps), then install 2.x from the download above. Your settings, tabs, notes and checklists stay on your PC and are there again after the install; you only need to sign in with Discord once more. From 2.0 on, updates install by themselves again.

## Your privacy

- The app never changes, injects into or reads the memory of a game. The Play button only starts
  the game, like a desktop shortcut.
- It sees which programs are running (to know which game you play), and only if you turn it on,
  it reads a game's own text log (for example Path of Exile 2's) on your PC. That stays on your PC.
- It downloads game info from our content site and updates from this repo.
- Signing in with Discord shares your Discord name, picture and server roles with the app's
  server, only to check that you're a member and what you're allowed to do.
- Reports you send (and any screenshot you attach) go to our staff in Discord for review.
- No ads, no tracking.

## Help

Ask in the `#lgb-companion` channel on the Let's Game Boys Discord, or use **Report a bug** in
Settings > About.

## Disclaimer

Keizer is a free fan project. It is not affiliated with, endorsed by or sponsored by any
game publisher or developer. Game names, logos and art belong to their owners. Game info is
gathered by the community and can be out of date after a patch. The app is provided as is,
without warranty of any kind.

The app's source code is private; this repo holds only the release files.
