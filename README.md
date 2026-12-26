# Among Us 透视小地图 + 一键修复破坏（C++）

[English](README.en.md) | 中文

Steam / Windows 11 版 Among Us 的 C++ 内部辅助。已在本机 **Among Us v19.1s (build 7784)、Unity 2022.3.44f1、Windows 11 x64** 上实测：注入、悬浮菜单、透视小地图、反应堆一键修复均正常。

![菜单](docs/menu.png)

![游戏内](docs/ingame.png)

社交预览（1280×640）：[docs/social-preview.png](docs/social-preview.png)

## 功能

- **透视小地图**：游戏左上角常驻悬浮窗，实时显示所有玩家位置，墙后/管道内同样可见；显示玩家名字、颜色、死亡/幽灵状态，用房间多边形和房间名标出地图结构。
- **一键修复破坏**：按 `F2` 或点菜单按钮，瞬间修复当前所有可修复破坏（反应堆、氧气、通讯、灯光）。修复走游戏自己的 `ShipStatus.RpcUpdateSystem`，由主机执行，不伪造网络包。
- **ImGui 菜单**：`Insert` 打开；可调节小地图大小、透明度、角落位置、地图翻转、房间名/玩家名/死亡显示。
- **加载器**：自动查找 `Among Us.exe`，找不到时通过 Steam 启动，然后注入 DLL。

## 使用

1. 启动 Steam 版 Among Us（在线/私人房或练习模式均可）。
2. 右键以管理员身份运行 `bin\Loader.exe`。程序会自动寻找进程并注入。
3. 进游戏后：

| 热键 | 功能 |
| --- | --- |
| `Insert` | 打开/关闭菜单 |
| `F1` | 打开/关闭透视小地图 |
| `F2` | 一键修复所有破坏 |

日志写在 DLL 同目录 `AmongUsCheat.log`，出问题先看这个文件。

## 编译

工程使用 C++17 + Win32/D3D11 + ImGui + MinHook，第三方源码已放在 `third_party`。

`build.bat` 会按顺序查找编译器：

1. `..\tools\zig\zig.exe`（本机使用 Zig 0.17.1，自带 clang/MinGW 运行时）
2. `..\tools\mingw64\bin\g++.exe`
3. PATH 里的 `g++`

然后生成：

- `bin\AmongUsCheat.dll`
- `bin\Loader.exe`

`third_party\libs\libd3dcompiler.a` 是为精简工具链生成的 `d3dcompiler_47.dll` 导入库（只导出 `D3DCompile`），构建时会自动使用。

## 实现要点

- **IL2CPP 反射**：运行时从 `GameAssembly.dll` 导出表取 `il2cpp_*` API，按类名/字段名解析 `PlayerControl`、`ShipStatus`、`NetworkedPlayerInfo`、`MapBehaviour` 等，不硬编码字段偏移。
- **主线程安全**：游戏对象只能在 Unity 主线程访问。DLL 用 MinHook 挂 `ShipStatus.FixedUpdate`，在游戏主线程更新玩家/地图/修复数据，D3D11 `Present` 线程只读快照并绘制 ImGui，避免渲染线程调用 Unity API 导致卡死/崩溃。
- **小地图底图**：通过 `il2cpp_resolve_icall("UnityEngine.Texture::GetNativeTexturePtr")` 拿到地图 Sprite 的原生 D3D11 纹理，在 `Present` 线程用 staging texture 回读并重新着色成深蓝色底图；房间结构来自 `ShipStatus.AllRooms` 的 `PolygonCollider2D.points`，按 `ShipStatus.MapScale` 对齐世界坐标。
- **修复**：读取 `ShipStatus.Systems` 判断破坏是否激活，再调用 `ShipStatus.RpcUpdateSystem`：
  - 反应堆 / 氧气：amount `16`（`ClearCountdown`）
  - 通讯：amount `16`
  - 灯光：发送本地 `SwitchSystem.ExpectedSwitches` 开关掩码

## 文件结构

```
AmongUsCheat/
├─ build.bat
├─ bin/                  Loader.exe / AmongUsCheat.dll
├─ docs/                 截图
├─ src/cheat/            DLL：反射层、游戏逻辑、ImGui 悬浮层
├─ src/loader/           注入器
└─ third_party/          ImGui、MinHook、d3dcompiler 导入库
```

## 已知限制

- 按当前游戏版本（v19.1s）的类名/字段布局实现；Among Us 更新后如果类名或字段变化，需要重新 dump `GameAssembly.dll` 做适配。反射层使用名称查找，通常只需改兼容表，不用改偏移。
- 一键修复覆盖反应堆、氧气、通讯、灯光；门是临时关闭、蘑菇混合会自动恢复，未纳入“修复”。
- 仅支持 D3D11 渲染；如果 forced 到 D3D12/Vulkan，悬浮层无法初始化。
- 原版没有客户端反作弊，但部分改装房的主机端 mod 可能记录/踢出异常修复。建议在私人房或练习模式使用。
- 小地图底图取的是游戏地图遮罩纹理；不同地图的房间多边形和名字会自动适配，但底图观感会随版本略有差异。
- 忠锅任簿偏肿裹忍,浙葛"父诸"视佳得,莺余梨克美尤者举化唷
