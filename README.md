# EMSP

**EMSP** is a free, personal desktop launcher for **Minecraft: Java Edition**, made for playing with a small group of friends. It is written in Rust (Tauri) and runs on Windows.

> **EMSP is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.**

**You must own Minecraft: Java Edition to play.** Sign in with the Microsoft account that owns the game.

## What it does

- Installs Minecraft: Java Edition, Fabric, Quilt, Forge and NeoForge, and keeps everything in separate instances.
- Finds and installs mods, resource packs, shaders, data packs and modpacks from **Modrinth** and **CurseForge**.
- Lets you build your own modpack and share it with friends by link; when you change it, their copy updates when they press *Play*.
- Changes the skin and cape of your Microsoft account.
- Picks and downloads the right Java version automatically.
- Updates itself (signed updates from this repository's releases).

## Accounts and the game files

- **Microsoft sign-in** uses Microsoft's official device-code flow with EMSP's own Azure app. You sign in on Microsoft's website; EMSP never sees your password. Tokens are stored in Windows Credential Manager.
- **Offline accounts** (for LAN or playing without internet) can only be added and used when EMSP already has a Microsoft account that owns Minecraft: Java Edition, the same rule as Prism Launcher.
- **EMSP does not redistribute the game.** Minecraft versions, libraries and assets are downloaded only from Mojang's official servers (`piston-meta.mojang.com`, `libraries.minecraft.net`, `resources.download.minecraft.net`) and verified by hash.

## Privacy

EMSP has no servers and collects no data. See [PRIVACY.md](PRIVACY.md).

## Download

Get the installer from [Releases](https://github.com/papelito69/Launcher-EMSP/releases/latest). Already installed copies update themselves.

## Terms of use

EMSP is provided free of charge for personal, non-commercial use, as is and without warranty. Your use of Minecraft is governed by the [Minecraft EULA](https://www.minecraft.net/eula) and the [Microsoft Services Agreement](https://www.microsoft.com/servicesagreement). Mods and modpacks belong to their authors and are downloaded from Modrinth and CurseForge under their own licenses.

Minecraft is a trademark of Mojang Synergies AB. Credits: visual design based on a client shared by a friend (Orbyn/ViscoSquad); Lora font (SIL Open Font License); CC0 wallpapers by neyfua.