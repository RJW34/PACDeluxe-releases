# PACDeluxe Downloads

Windows installers and signed auto-update metadata (`latest.json`) for **PACDeluxe** are published in this repository's [Releases](https://github.com/RJW34/PACDeluxe-releases/releases) section.

## Installing

1. Download either the x64 **MSI** (`PACDeluxe_*_x64_en-US.msi`) or **NSIS setup executable** (`PACDeluxe_*_x64-setup.exe`) from the latest release.
2. Run the installer. Future releases update automatically from this repository's updater endpoint.
3. Users upgrading from PACDeluxe `2.2.0` or earlier must install manually once; older versions cannot reach this public updater endpoint.

## Attribution & Fair Play

Pokémon Auto Chess is a fan-made, non-profit game. All Pokémon rights belong to their respective owners. PACDeluxe bundles the upstream client as a native desktop performance wrapper without altering competitive game rules, server logic, or hidden game information.

- Upstream project (GPL-3.0): [Pokémon Auto Chess](https://github.com/keldaanCommunity/pokemonAutoChess)
- Each release includes `build-info.json` documenting the exact pinned upstream commit and runtime file hashes.
