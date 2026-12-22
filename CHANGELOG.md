# Changelog

Changes made in this fork of [Shaiya Core](https://github.com/Spelunkern/Shaiya-Core), newest first. Upstream releases are not listed.

## 2026-08-24

- Skillcut detection in EtainShield: an attack followed by a channeled item.

## 2026-07-09

- Weapon skins can only be equipped with an owned item; the `/wskin` command was removed.

## 2026-07-06

- The map editor is limited to admin accounts.

## 2026-07-05

- Server commands `/mmake`, `/giveitem` and `/mera`.
- The weapon skin box is shown in an empty inventory too.

## 2026-07-03

- Larger hover area on the recreation slot.

## 2026-07-02

- Server-validated weapon skins with database persistence.

## 2026-06-29

- Auto-login inside the game process.
- Optional single-use launch nonce for the login handshake.
- The map editor warns when the extracted `Data` folder is missing.

## 2026-06-23

- Kick and ban enforcement for EtainShield, bound item protection, client anti-tamper, hardware ID block at handshake, database security log.

## 2026-06-18

- HP bars above characters.

## 2026-06-16 to 2026-06-17

- World map editor with terrain painting, slope alignment and WLD export.

## 2026-06-08

- Per-IP login throttling and login audit log.
- `game.exe` integrity check at the login handshake.
- Connection and packet rate limits on the game server.

## 2026-06-02 to 2026-06-04

- PBKDF2 password check and HMAC token login.
- Extended PvP rank icons.
- Support for an encrypted `data.sah`.

## 2026-05-20 to 2026-05-24

- GM tools panel with item search, EFT browser, command list and screen capture.
- Reorganized GM commands.
- Roulette extensions.
