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
