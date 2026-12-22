# Shaiya Core Fork

C++ DLL modules that patch the Shaiya Episode 6 client (`Game.exe`) and the server services (`ps_game.exe`, `ps_login.exe`, `ps_dbAgent.exe`) of a private server. This repository is a fork of [Shaiya Core](https://github.com/Spelunkern/Shaiya-Core). It adds login and anticheat hardening, a weapon skin system, GM tools and an in-game map editor.

## What this fork adds

The main source file is given for each item. Dates and order are in [CHANGELOG.md](CHANGELOG.md).

### Login and client integrity

- **Password check in the login module**: checks a time-limited HMAC token or a PBKDF2-SHA256 hash and passes the result to the login procedure (`sdev-login/src/gm_security.cpp`).
- **Login throttling**: blocks an IP after 5 failures in 10 minutes and locks an account after 15. Only logins with no readable stored hash count as failures; a wrong password checked against a stored hash is not counted (`sdev-login/src/main.cpp`).
- **Client verification**: the login handshake checks a client token (or a single-use nonce) and a hash of the `game.exe` code section (`sdev-login/src/main.cpp`, `sdev-client/src/sah_decrypt.cpp`).
- **Hardware ID**: records it per account, checks its signature and a block list (`sdev-client/src/hwid.cpp`, `sdev-login/src/gm_security.cpp`).
- **Client anti-tamper**: looks for debuggers, injected DLLs, changes to the game code and known cheat tools, and reports them (`sdev-client/src/anti_tamper.cpp`).
- **Encrypted `data.sah`**: decrypts an AES-256-GCM archive with a key passed by the launcher (`sdev-client/src/sah_decrypt.cpp`).
- **Auto-login** with credentials passed by the launcher (`sdev-client/src/auto_login.cpp`).
- **Audit logs** for logins and security events, the latter also written to the database (`sdev-login/src/login_logger.cpp`, `sdev/src/security_logger.cpp`).

### Game server protection

- **EtainShield enforcement**: log-only, kick and ban settings for the speed and range checks, plus detection of the "skillcut" pattern (attack followed at once by a channeled item) (`sdev/src/etain_shield.cpp`). These settings default to log only, but skill attacks out of range are always rejected, without a log entry.
- **Bound item protection**: items with `ReqOg >= 1` cannot go through drop, trade, battle, player market or guild warehouse (`sdev/src/utilities.cpp`).
- **Rate limits**: 5 connections per IP per 60 seconds and 300 packets per second per connection (`sdev/src/connection_guard.cpp`).

### Gameplay and interface

- **Weapon skins**: drag an owned weapon onto the box next to the weapon slot to change the weapon's appearance without changing stats; right-click the box to remove it. The server validates and stores the choice (`sdev/src/weapon_skin.cpp`, `sdev-client/src/weapon_skin.cpp`).
- **Roulette extensions**: featured reward, guaranteed reward after a number of spins, recent winners and new wheel effects (`sdev/include/shaiya/Roulette.cpp`, `sdev-client/src/imgui_layer_roulette.cpp`).
- **HP bars** above characters, toggled with `/hpbars on|off` (`sdev-client/src/imgui_layer_character_visual_debug.cpp`).
- **Extended PvP rank icons** from a custom texture (`sdev-client/src/rank_icon.cpp`).
- **Weapon enchant effects** on characters from enchant step 5, 10, 15 and 20, using `Armor_Enchant_*.eft` files that are not in this repository (`sdev-client/src/name_color.cpp`).
- **Item mall preview** of mounts and weapon skins (`sdev-client/src/itemmall.cpp`; the source comment says it is a port from Shaiya-Client-Ep6).
- **`/eft`** plays an effect file on your own character (`sdev-client/src/command.cpp`).

### GM and content tools

The client panels open only for admin accounts.

- **World map editor** (`F5`): place and move models, paint terrain, export WLD (`sdev-client/src/imgui_layer_map_editor.cpp`).
- **GM tools panel** (`F7`): item search, weapon skin items, GM command list, EFT browser, screen coordinate capture (`sdev-client/src/custom_gm_panel.cpp`).
- **Layout tuning panels** for the roulette and for titles, names and HP bars, opened from the `F9` debug panel (`sdev-client/src/imgui_layer_roulette_layout_debug.cpp`, `sdev-client/src/imgui_layer_character_visual_debug.cpp`).
- **Server commands** `/mmake`, `/giveitem` and `/mera` (`sdev/src/command_manager.cpp`).

## From upstream

The base framework is Shaiya Core: EP6.4 equipment and packets, cross-faction features, raid 150, item effects, synergies, reward bar, roulette, remote teleport, the chat overlay with emoji and GIF tokens, and more. See the [upstream repository](https://github.com/Spelunkern/Shaiya-Core) for its description, releases and bundles, and the module READMEs listed below. Upstream shares bundles, guides and support on its Discord: https://discord.gg/ZUSuWQsRMB

## Repository Layout

- `sdev/` - game-service/server hooks, packet handlers, configuration loaders, and gameplay fixes.
- `sdev-client/` - `Game.exe` hooks, ImGui overlay, UI patches, and client quality-of-life features.
- `sdev-login/` - login-service hooks.
- `sdev-db/` - database-agent hooks.
- `shaiya/` - shared game structures, enums, and packet definitions.
- `util/` - common memory patching helpers.
- `external/` - vendored third-party code used by client features.
- `mini-gmp/` - vendored dependency used by the project.

## Build

This project targets Windows, Visual Studio 2022/MSBuild, and x86 builds. The client also needs the Microsoft DirectX SDK (June 2010). Restore the NuGet package used by `util` (`Microsoft.DXSDK.D3DX`) before the first build:

```powershell
nuget restore .\Shaiya-Core.sln
```

**Post-build deploy:** the Release build of `sdev-client` runs `deploy-sdev-client.ps1`, which is written to upload the DLL to the author's own server. Disable it with `/p:PostBuildEventUseInBuild=false`, or edit the script for your environment.

Server module:

```powershell
MSBuild.exe .\Shaiya-Core.sln /t:sdev /p:Configuration=Release /p:Platform=x86 /m
```

All DLL modules:

```powershell
MSBuild.exe .\Shaiya-Core.sln /p:Configuration=Release /p:Platform=x86 /p:PostBuildEventUseInBuild=false /m
```

Client module:

```powershell
MSBuild.exe .\Shaiya-Core.sln /t:sdev-client /p:Configuration=Release /p:Platform=x86 /p:PostBuildEventUseInBuild=false /m
```

`build-client.cmd` and `build-client.ps1` wrap the client build (`-Configuration Debug|Release`, `-Target Build|Rebuild|Clean`); they do not disable the post-build step. Build outputs are ignored by git.

## Configuration

Runtime behavior is controlled through external files such as `CONFIG.INI`, server-side `.ini` files, PNG interface assets, and feature-specific configuration files. Keep production secrets and server-specific private data out of commits.

- Cosmetic and visual features can be toggled through commands such as `/wings off`, `/pets off`, `/costumes off`, `/titles off`, `/colour off`, and `/effects off`.
- FPS boost can also be controlled manually with `/fpsboost on` and `/fpsboost off`.
- Level cap and enchant cap are configured server-side through `ServerConfig.ini`.
- `/font` changes the live game font and persists the selected font properties.
- In-game ImGui buttons provide quick access to Roulette, rewards, remote NPCs, and quick visual settings where those features are enabled.

## Running this fork

Building the DLLs is not enough: this fork expects parts that are not in this repository.

- **A launcher.** `sdev-client` closes the game unless the `SDEV_SEC_TOKEN` environment variable is set, so `SKIPUPDATER` alone no longer allows starting `Game.exe` directly. The launcher also supplies the archive key, the auto-login credentials and the hardware ID files.
- **A web endpoint for tamper reports.** Its host and path are fixed in `sdev-client/src/anti_tamper.cpp`.
- **Matching client and login modules.** `sdev-login` rejects clients that do not send the extended handshake with a valid token and game hash.
- **Login settings** in `GMSecurity.ini`: `[SETTINGS]` `ClientSecret`, `TokenSecret`, `GameHashHex`, `UseLaunchNonce`; `[HWID]` `HwidSigKey`, `EnforceKick`. Tamper kicks are set under `[ANTI_TAMPER]`.
- **Database objects** such as `SecurityEvents`, `BlockedHWID`, `GameLaunchNonces` and `CharWeaponSkins`, and a `usp_Try_GameLogin_Taiwan` procedure that accepts the parameters this fork passes. The added SQL files (`create_gss.sql`, `check_tables.sql`) do not create these.
- **Database credentials** in the system environment variables `SHAIYA_LOGDB_USER`, `SHAIYA_LOGDB_PWD`, `SHAIYA_SKINDB_USER` and `SHAIYA_SKINDB_PWD`. Without them, database logging and skin persistence are disabled.
- **Weapon skin list** in `Data\WeaponSkins.ini`, one `type,typeId` per line.
- **Server paths.** Several settings and log paths are fixed under `C:\ShaiyaServer\`.

## State

This is a working fork tied to one server setup: addresses, paths and launcher expectations are written into the source. Upstream describes its v1.3 release as stable; that statement does not cover the changes listed here.

## Feature Documentation

- Client features are documented in `sdev-client/README.md`.
- Server features are documented in `sdev/README.md`.
- Shared packet/structure notes are documented in `shaiya/README.md`.

## Special Thanks

This project exists thanks to Bowie's work and contributions to the Shaiya community through the Episode 6 and Shaiya Essentials repositories. Without that foundation, Shaiya Core would not be what it is today.

The Shaiya development community changed because of that effort and standard of quality. Core aims to carry that spirit forward with the same level of care, respect, and long-term usefulness.

Thank you, my friend, for everything.

## License

This project's own code is licensed under the BSD 3-Clause License. See `LICENSE`.


## Disclaimer

This project is provided as-is, without warranties. Test every patch in a controlled environment before using it in production.
