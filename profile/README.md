# neural-smith

A forge of open-source utilities. Small, practical tools, thoughtfully made.

## Projects

| Project | Description | Links |
|---------|-------------|-------|
| **[Print Creator](https://github.com/neural-smith/print-creator)** | Standalone photo-layout and print-export application for Linux, written in Rust. digiKam-compatible templates, PDF export, scriptable CLI. | [Releases](https://github.com/neural-smith/print-creator/releases) · [Flatpak (auto-updating)](https://neural-smith.github.io/flatpak-repo/org.neural_smith.PrintCreator.flatpakref) · [Web Editor](https://neural-smith.github.io/print-creator/) |
| **[Flatpak Repository](https://github.com/neural-smith/flatpak-repo)** | Self-hosted AetherPak Flatpak repository publishing signed, auto-updating Flatpaks from GHCR + GitHub Pages. | [Landing Page](https://neural-smith.github.io/flatpak-repo/) · [Install .flatpakref](https://neural-smith.github.io/flatpak-repo/org.neural_smith.PrintCreator.flatpakref) |
| **[Organization Website](https://github.com/neural-smith/neural-smith.github.io)** | JavaScript-free Jekyll catalog for Neural Smith tools. | [https://neural-smith.github.io/](https://neural-smith.github.io/) |

## Installation

Print Creator is available as an auto-updating Flatpak:

```bash
flatpak install --user https://neural-smith.github.io/flatpak-repo/org.neural_smith.PrintCreator.flatpakref
flatpak update --user org.neural_smith.PrintCreator
```

Or download standalone releases (Flatpak, AppImage, ELF) from [GitHub Releases](https://github.com/neural-smith/print-creator/releases).

## License

All projects are open source. Check individual repositories for license details.
