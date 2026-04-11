# Flatpak Apps

A collection of flatpak wrapped GUI apps.

## Requirement

- Command tool `flatpak-builder`. [(Building Introduction)](https://docs.flatpak.org/en/latest/building-introduction.html)
- A good Internet access that can download files from Github via command line.
- [Warehouse](https://flathub.org/apps/io.github.flattool.Warehouse) is recommended.

## Usage

1. Run command `git clone https://github.com/signdo/flatpak-apps.git`
2. Enter a APP project, such as `cd ./flatpak-apps/net.huangyuhui.HMCL`.
3. Run script `./build.sh` and waiting for finish.
4. Run command `flatpak install --user net.huangyuhui.HMCL.flatpak` to install APP. Or you can install [Warehouse](https://flathub.org/apps/io.github.flattool.Warehouse) then double click file `net.huangyuhui.HMCL.flatpak` to install it.

## App List

### HMCL

![](https://raw.githubusercontent.com/signdo/flatpak-apps/refs/heads/main/net.huangyuhui.HMCL/images/main_page.webp)

- [Source Code](https://github.com/HMCL-dev/HMCL)
- [Home Page](https://hmcl.huangyuhui.net/)

HMCL is an open-source, cross-platform Minecraft launcher that supports Mod Management, Game Customizing, ModLoader Installing (Forge, NeoForge, Fabric, Quilt, LiteLoader, and OptiFine), Modpack Creating, UI Customization, and more.

HMCL has amazing cross-platform capabilities. Not only does it run on different operating systems like Windows, Linux, and macOS, but it also supports various CPU architectures such as x86, ARM, RISC-V, MIPS, and LoongArch. You can easily enjoy Minecraft across different platforms through HMCL.

### FlClash

![](https://raw.githubusercontent.com/signdo/flatpak-apps/refs/heads/main/io.github.chen08209.FlClash/images/desktop.gif)

- [Source Code](https://github.com/chen08209/FlClash)

A multi-platform proxy client based on ClashMeta, simple and easy to use, open-source and ad-free.

- ✈️ Multi-platform: Android, Windows, macOS and Linux
- 💻 Adaptive multiple screen sizes, Multiple color themes available
- 💡 Based on Material You Design, Surfboard-like UI
- ☁️ Supports data sync via WebDAV
- ✨ Support subscription link, Dark mode

### qBittorrent Enhanced Edition

![](https://raw.githubusercontent.com/signdo/flatpak-apps/refs/heads/main/io.github.c0re100.qBittorrentEnhancedEdition/images/1.webp)

- [Source Code](https://github.com/c0re100/qBittorrent-Enhanced-Edition)

qBittorrent is a bittorrent client programmed in C++ / Qt that uses libtorrent (sometimes called libtorrent-rasterbar) by Arvid Norberg.

It aims to be a good alternative to all other bittorrent clients out there. qBittorrent is fast, stable and provides unicode support as well as many features.

- Features:
    1. Auto Ban Xunlei, QQ, Baidu, Xfplay, DLBT and Offline downloader
    2. Auto Ban Unknown Peer from China Option (Default: OFF)
    3. Auto Ban BitTorrent Media Player Peer Option (Default: OFF)
    4. Peer whitelist/blacklist
