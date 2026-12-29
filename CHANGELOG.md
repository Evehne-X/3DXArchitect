# Changelog

Versions are dated: `yy.mm.dd.hhmm`.

## 26.12.29.2113

### Fixed

- **Crash at startup** with "Failed to resolve Python.Runtime.Loader.Initialize" when the
  downloaded zip had not been unblocked in Windows. Unblocking is no longer needed.
- **Old EvehneDXTools screen showing up in 3DX Architect**: both programs used the same local
  port. 3DX Architect now has its own, so both can stay open at the same time.

### Good to know

- Keep the new `3DXArchitect.exe.config` file next to `3DXArchitect.exe`: it prevents the
  startup crash.
- Display settings (view, panels, snapping...) reset once with this update. Your projects and
  rooms are not affected.
- To update, close the app and extract the new zip over your existing folder.

Thanks to the user who reported both issues and tracked down their cause!

## 26.12.29.0108

First public beta.

- **3D Builder** for 3DXChat rooms (`.world` files): place, move, rotate, scale, group, mirror,
  align and repeat objects, with snapping and an object tree.
- **Floor-plan mode**: draw walls, floors, doors, windows and stairs in 2D and get the 3D
  geometry, on several levels.
- **Paint tools**: eyedropper and paint bucket for textures and colors.
- **Palette Manager** for your in-game color palette.
- **Projects**: import and conversion of `.world` files, with a compilation history.
- **3D tools** by DrGrafenberg.
- **Built-in help**, searchable, in English, French and German.
