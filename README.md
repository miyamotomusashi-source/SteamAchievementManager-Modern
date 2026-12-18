# SteamAchievementManager-Modern

A modernized fork of [Steam Achievement Manager](https://github.com/gibbed/SteamAchievementManager) by Rick Gibbed, based on version 7.0.41.

> **This is an unofficial, modified version.** It is not made or supported by the original author. Please don't report issues with this fork to the original repository.

## What's new

### Select all and bulk unlock
- Every game card has a checkbox. Tick games by clicking the box, pressing **Space**, or **Ctrl+click**.
- **Select all** (or **Ctrl+A**) ticks every game currently shown, so you can search or filter first to narrow it down. **Clear** unticks everything.
- **Unlock N games** asks you to confirm, then goes through the ticked games one at a time, with a progress bar and a per-game log (unlocked / already complete / no achievements / failed).
- **Stop** finishes the current game cleanly before stopping. It never cuts a game off mid-save.
- Protected achievements (locked server-side by the developer) are skipped, the same rule as the original SAM.

### Modern look
- Dark theme throughout: dark title bar, flat tabs, rounded buttons, dark scroll bars and list headers.
- The game list is now a responsive grid of cards with each game's store art.
- Search boxes with placeholder text, and type-to-find in the game grid.
- The achievement window shows the game name and "X of Y unlocked (Z%)" at the top, with labelled **Lock all / Invert / Unlock all** buttons.

### For developers
- New command-line mode: `SAM.Game.exe <appid> --unlock-all [--dry-run]` unlocks every non-protected achievement in one game without opening a window, and prints a `SAM-RESULT` or `SAM-ERROR` line. `--dry-run` only reports what it would do.
- Builds with the plain .NET SDK, no Visual Studio needed:
  `dotnet build SAM.sln -c Release -p:Platform=x86` (output goes to `upload\`).

## Install
1. Download `SAM-Modern-7.1.0.zip` below and unzip it to any folder **outside** your Steam folder.
2. Make sure Steam is running and you're logged in.
3. Run `SAM.Picker.exe`.

Needs Windows with .NET Framework 4.8 (included in Windows 10 and 11).

## Good to know
- While bulk unlock is working on a game, Steam briefly shows you as **playing** that game, so friends may see a run of games flash by.
- Unlocking is permanent on your profile until you re-lock it. To undo a game, open it on its own and use **Lock all**, then **Commit changes**.
- Try it on one or two games first before selecting your whole library.
- Use at your own risk. Changing achievements may go against some games' rules, so avoid it for games where that matters to you (for example competitive multiplayer).

## Credits and license
- Original Steam Achievement Manager © Rick Gibbed, released under the zlib license. This fork keeps that license; see `LICENSE.txt`.
- Icons from the [Fugue Icons](https://p.yusukekamiyamane.com/) set, as in the original.
- Modified by miyamotomusashi. Altered source files are marked as such, as the zlib license requires.
