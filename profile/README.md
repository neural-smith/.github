# neural-smith

A forge of open-source utilities. Small, practical tools, thoughtfully made.

## Projects

| Project | Description | Links |
|---------|-------------|-------|
| **[Print Creator](https://github.com/neural-smith/print-creator)** | Standalone photo-layout and print-export application for Linux, written in Rust. digiKam-compatible templates, PDF export, scriptable CLI. | [Releases](https://github.com/neural-smith/print-creator/releases) · [Flatpak (auto-updating)](https://neural-smith.github.io/flatpak-repo/org.neural_smith.PrintCreator.flatpakref) · [Web Editor](https://neural-smith.github.io/print-creator/) |
| **[HyTail](https://github.com/neural-smith/HyTail)** | Private TCP/UDP bridges for games and other services using Tailcat. Presets for Hytale, Minecraft, Terraria with automatic invitation detection. | [Releases](https://github.com/neural-smith/HyTail/releases) · [Flatpak (auto-updating)](https://neural-smith.github.io/flatpak-repo/org.neural_smith.HyTail.flatpakref) · [Flatpak Repository](https://neural-smith.github.io/flatpak-repo/) |
| **[Flatpak Repository](https://github.com/neural-smith/flatpak-repo)** | Self-hosted AetherPak Flatpak repository publishing signed, auto-updating Flatpaks from GHCR + GitHub Pages. | [Landing Page](https://neural-smith.github.io/flatpak-repo/) · [Install .flatpakref](https://neural-smith.github.io/flatpak-repo/org.neural_smith.PrintCreator.flatpakref) |
| **[Organization Website](https://github.com/neural-smith/neural-smith.github.io)** | JavaScript-free Jekyll catalog for Neural Smith tools. | [https://neural-smith.github.io/](https://neural-smith.github.io/) |

## Installation

### Print Creator

Flatpak (auto-updating):

```bash
flatpak install --user https://neural-smith.github.io/flatpak-repo/org.neural_smith.PrintCreator.flatpakref
flatpak update --user org.neural_smith.PrintCreator
```

Or download standalone releases (Flatpak, AppImage, ELF) from [GitHub Releases](https://github.com/neural-smith/print-creator/releases).

### HyTail

Flatpak (auto-updating):

```bash
flatpak install --user https://neural-smith.github.io/flatpak-repo/org.neural_smith.HyTail.flatpakref
flatpak update --user org.neural_smith.HyTail
```

Or download standalone releases (Flatpak, ZIP, APK) from [GitHub Releases](https://github.com/neural-smith/HyTail/releases).

## License

All projects are open source. Check individual repositories for license details.