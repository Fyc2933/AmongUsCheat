# Among Us ESP Minimap + One-Click Sabotage Repair (C++)

A C++ internal helper for the Steam / Windows 11 version of Among Us. Tested locally on **Among Us v19.1s (build 7784), Unity 2022.3.44f1, Windows 11 x64**: injection, in-game menu, ESP minimap, and reactor repair all work.

[中文](README.md) | English

![Menu](docs/menu.png)

![In-game](docs/ingame.png)

Social preview (1280×640): [docs/social-preview.png](docs/social-preview.png)

## Features

- **ESP minimap**: An always-on overlay in the top-left corner that shows every player's position in real time, including through walls and inside vents. It also displays player names, colors, and dead/ghost status, and outlines the map with room polygons and room names.
- **One-click sabotage repair**: Press `F2` or click the menu button to instantly repair all currently repairable sabotages (Reactor, O2, Comms, Lights). Repairs go through the game's own `ShipStatus.RpcUpdateSystem` and are executed by the host, so no forged network packets are used.
- **ImGui menu**: Press `Insert` to open. Adjust minimap size, opacity, corner position, map flip, and room/player/death visibility.
- **Loader**: Finds `Among Us.exe`; if the game is not running, it launches it through Steam and then injects the DLL.

## Usage

1. Launch the Steam version of Among Us (online/private lobby or Practice mode).
2. Right-click `bin\Loader.exe` and choose **Run as administrator**. It finds the process and injects automatically.
3. In game:

| Hotkey | Function |
| --- | --- |
| `Insert` | Open/close the menu |
| `F1` | Toggle the ESP minimap |
| `F2` | Repair all sabotages |

The log is written to `AmongUsCheat.log` next to the DLL. Check it first if something goes wrong.

## Build

The project uses C++17 + Win32/D3D11 + ImGui + MinHook. Third-party sources are bundled under `third_party`.

`build.bat` looks for a compiler in this order:

1. `..\tools\zig\zig.exe` (Zig 0.17.1 on this machine, bundled clang/MinGW runtime)
2. `..\tools\mingw64\bin\g++.exe`
3. `g++` in PATH

It then produces:

- `bin\AmongUsCheat.dll`
- `bin\Loader.exe`

`third_party\libs\libd3dcompiler.a` is an import library for `d3dcompiler_47.dll`, generated for the lightweight toolchain (it exports only `D3DCompile`). The build uses it automatically.

## Implementation Notes

- **IL2CPP reflection**: At runtime, the DLL resolves the `il2cpp_*` APIs exported by `GameAssembly.dll` and looks up `PlayerControl`, `ShipStatus`, `NetworkedPlayerInfo`, `MapBehaviour`, and other classes by class/field name rather than hard-coded field offsets.
- **Main-thread safety**: Unity objects may only be accessed from Unity's main thread. The DLL uses MinHook to hook `ShipStatus.FixedUpdate`, updating player/map/repair data on the game's main thread. The D3D11 `Present` thread only reads a snapshot and draws ImGui, avoiding freezes or crashes caused by calling Unity APIs from the render thread.
- **Minimap background**: The map Sprite's native D3D11 texture is obtained through `il2cpp_resolve_icall("UnityEngine.Texture::GetNativeTexturePtr")`. On the `Present` thread it is read back through a staging texture and recolored into a dark-blue base. Room geometry comes from `PolygonCollider2D.points` on the colliders in `ShipStatus.AllRooms`, aligned to world coordinates using `ShipStatus.MapScale`.
- **Repair**: The DLL reads `ShipStatus.Systems` to check whether a sabotage is active, then calls `ShipStatus.RpcUpdateSystem`:
  - Reactor / O2: amount `16` (`ClearCountdown`)
  - Comms: amount `16`
  - Lights: sends the local `SwitchSystem.ExpectedSwitches` switch mask

## Layout

```
AmongUsCheat/
├─ build.bat
├─ bin/                  Loader.exe / AmongUsCheat.dll
├─ docs/                 Screenshots
├─ src/cheat/            DLL: reflection layer, game logic, ImGui overlay
├─ src/loader/           Injector
└─ third_party/          ImGui, MinHook, d3dcompiler import library
```

## Known Limitations

- The implementation follows the class names/field layout of the current game version (v19.1s). If a future Among Us update changes class or field names, `GameAssembly.dll` must be dumped again for adaptation. The reflection layer looks everything up by name, so usually only the compatibility table needs updating, not the offsets.
- One-click repair covers Reactor, O2, Comms, and Lights. Doors close only temporarily, and the mushroom mixup heals automatically, so neither is included as a "repair".
- D3D11 only. If the game is forced to D3D12/Vulkan, the overlay cannot initialize.
- The vanilla game has no client-side anti-cheat, but host-side mods in some modded lobbies may log or kick for abnormal repairs. Private lobbies or Practice mode are recommended.
- The minimap background uses the game's map mask texture. Room polygons and names adapt automatically across maps, but the visual appearance of the base map may vary slightly between game versions.
- Anyone who sees this is gay.
