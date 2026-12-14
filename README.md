# +MC

+MC (PlusMC) is a Minecraft Java Edition server written in C++20. It is built
around the vanilla game's own data and behavior, with a focus on performance
and a small, understandable codebase.

The server currently targets Minecraft 26.3 (protocol 777). Translation for
older clients is in progress, but not every legacy protocol is supported yet.

## What it does

- Generates and streams the overworld, including caves, biomes, structures,
  and lighting.
- Handles login, configuration, chunk streaming, chat, movement, inventory,
  containers, and world persistence.
- Implements survival gameplay: health, hunger, damage, mobs, breeding,
  villagers and trading, brewing, enchantments, advancements, and scoreboards.
- Supports redstone, pistons, fluids, TNT, fire, weather, and scheduled block
  ticks.
- Provides a [native C/C++ mod SDK](docs/NATIVE_SDK.md) with hot reload,
  signed packages and examples including [Frost](examples/frost/README.md),
  an enchanted sword and armour set with custom abilities.
- Opens the native client title screen from [PlusMC Launcher](docs/LAUNCHER_UI.md).
  Manage servers in the game and install signed packs under **Browse** in the launcher.
- Includes tools for inspecting and running Pumpkin WASM plugins.
- Borrows game resources read-only from your [local installation](NOTICE.md#mojang-data).
  The installation must remain available. PlusMC never needs a second asset tree.

## Launch the client

On macOS, open `dist/desktop/PlusMC.app` after [packaging](docs/LAUNCHER_UI.md#build-and-verify).
Choose **Play** for the native title screen or **Multiplayer** for the in-game
server list. **Add Server** saves an address and **Direct Connection** joins once.
For signed packs, quit the game, open **Browse**, select a saved server and choose **Check for mods**.

The [profile menu](docs/LAUNCHER_UI.md#profiles-and-appearance) lets you change your
name and woodland background. After [one-time setup](launcher/desktop/README.md#online-profiles),
**Sign in with Microsoft** opens a macOS sign-in window for your Java Edition account.
**Lobby** offers an optional Poly+ connection after sign-in and consent.

## Build

You need CMake 3.24 or newer, a C++20 compiler, Ninja, zlib, OpenSSL, and
libcurl or the `curl` command-line tool.

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

The main server binary is `build/src/plusmc`. On Windows, use an MSYS2 UCRT64
shell and the `windows-mingw` CMake preset.

## Run

Online mode is the default:

```bash
./build/src/plusmc --host 0.0.0.0 --port 25565 --motd "A +MC server"
```

For a local or offline server:

```bash
./build/src/plusmc --host 0.0.0.0 --port 25565 --offline-mode --motd "A +MC server"
```

To identify a local server release, point the [metadata reader](tools/vanilla-data/README.md)
at its installed jar.

```bash
./build/plusmc-vanilla-data --jar /path/to/installed/server.jar --out data/vanilla
```

This writes only compatibility metadata. Joins also need the separate protocol
files `clientconfig/registries/*.txt` and `clientconfig/tags.bin`. Use
`--version-name` and `--protocol` to override the advertised version.

For template structures and fossils, the server reads an installed [26.2 profile](docs/WORLDGEN_PARITY.md#installed-templates) in memory. Without that profile the server warns and omits those features.

## Status

+MC is under active development. The core server and the current-version join
flow work, but some features are incomplete and behavior can change between
commits. It is not yet a drop-in replacement for a production Paper or Vanilla
server.

## License

The engine is licensed under GPLv3. The native plugin API is available under
either MIT or Apache-2.0. Mojang's game data is not included and remains subject
to Mojang's own terms.
