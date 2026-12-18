# Mote Crystal · Cursor preview 0.1

![Pointer design](Crystal.png)

[设计规范](DESIGN.md) · Ice-blue faceted cursors for Mote Linux.

## macOS · experimental

Import Mote-Crystal.cape into [Mousecape](https://github.com/alexzielenski/Mousecape/releases), then apply Mote Crystal. Arrow and Wait only; 32 pt, 1× and 2×. Use Restore Defaults to revert. Not tested on macOS 27. Do not disable platform protections. Regenerate with Node.js and librsvg: node crystal.mjs.

## Linux · source preview

With Node.js, librsvg and xcursorgen, run node build.mjs ./build in a fresh checkout. Copy build/Mote-Crystal into ~/.local/share/icons/ and select Mote Crystal. Adwaita fallback. Use a new output directory for each build. Raster-only validation: node build.mjs ./build --frames-only. Native Wayland and XWayland verification pending.
