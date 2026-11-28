# Bans_s2m

Bans for CS2 servers as one [Source2Mod](https://source2mod.net) SourcePawn plugin: by SteamID or IP, with a duration and a reason, kept in a database through Source2Mod's SQL (SQLite out of the box, MySQL to share the bans between servers) and checked when a player connects — what SourceMod's basebans does, with a database instead of `banned_user.cfg`. The plugin is `bans` (`bans.smx`).

## Install

Drop the release's `addons/source2mod` next to the other Source2Mod files:

- `plugins/bans.smx`
- `translations/bans.phrases.txt`

The bans go into the table `s2m_bans` of the `default` connection of `addons/source2mod/configs/databases.json` (SQLite `data/source2mod.sq3` unless you change it); the plugin creates the table. For bans shared by several servers, point every server at the same MySQL connection.

On the first start Source2Mod writes `addons/source2mod/configs/bans/config.json`; a change to it is picked up while the server runs.

| Key | Default | |
|---|---|---|
| `Database` | `default` | the connection of `configs/databases.json` |
| `RefreshSeconds` | `60` | how often the active bans are read again (bans other servers wrote, unbans) |
| `Activity/Enabled` | `true` | tell everybody in chat who was banned |
| `Activity/ShowNames` | `true` | name the admin in it; `false` shows `ADMIN` |

## Commands

Each command is its name on the console and `!<name>` / `/<name>` in chat. The engine already has `banip`, so on the console that one is `sm_banip`; in chat it is `!banip` all the same (Source2Mod v1.0.70 or newer, which takes a chat command without its `sm_` prefix; an older core wants `!sm_banip`).

| Command | | Permission |
|---|---|---|
| `ban <target> <time> [reason]` | a player on the server, by SteamID | `admin.ban` |
| `sm_banip <target\|ip> <time> [reason]` | an address: a player's, or one typed in | `admin.ban` |
| `addban <steamid> <time> [reason]` | somebody who need not be on the server; any SteamID form | `admin.ban` |
| `unban <steamid\|ip>` | lift every active ban of it | `admin.unban` |
| `baninfo <steamid\|ip>` | the last 10 bans of it, active or not, in the console | `admin.ban` |

The time is minutes, or `30m`, `2h`, `1d`, `1w`; `0` bans for good, which takes `admin.ban.permanent` as well (the server console may). Targeting and immunity are the core's; `addban` checks immunity by SteamID, so nobody bans an admin above them.

`ban` bans the SteamID only and `sm_banip` the address only, as in SourceMod: an address can be shared (a LAN, a café).

## How the check works

The active bans are kept in memory, read from the database at the start, on every map and every `RefreshSeconds`, and updated by this server's own bans at once. So the check on connect needs no query:

- a banned SteamID is turned away in `ClientConnect`, before it takes a slot, with the reason and how long it lasts;
- a banned address is kicked as soon as the client is connected (the engine has the address only then);
- once a player is in, one query asks the database again, for a ban another server wrote since the last refresh.

A banned player finds the reason in their console; CS2 shows a kicked or refused player its own text.

An unban marks the row (`removed`, `removed_by`) instead of deleting it, so `baninfo` keeps the history. Every ban and unban is logged with the admin's SteamID.

## Build

Against the Source2Mod SDK (`SOURCE2MOD_SDK`), same as the other Source2Mod plugins:

```bash
export SOURCE2MOD_SDK=/path/to/source2mod-sdk
# CMake
cmake -S . -B build -G Ninja && cmake --build build
# AMBuild (what the CI uses)
mkdir build && cd build && python ../configure.py && ambuild
```

The include set and spcomp come from the SDK (`SPCOMP` overrides spcomp). The plugin lands in `build/addons/source2mod/plugins/bans.smx`, the phrases next to it in `translations/`.

A line appended to `pushbuild.txt` on `main` makes the CI cut the next tag and publish the release (one archive: a `.smx` is the same on Linux and Windows).

## Translations

`translations/bans.phrases.txt` has every language of the core's `configs/languages.cfg` — the 32 SourceMod shipped for CS:GO, English and Czech included — in that one file; the targeting errors come from the core's `common.phrases`. A language of your own goes next to them in each phrase; a phrase it lacks falls back to English.

## License

GPLv3, with the same linking exception as Source2Mod. See `LICENSE`.
