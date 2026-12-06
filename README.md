# DeSplat

Unified Gaussian Splat toolkit combining:

- **supersplat/** — 3D Gaussian Splat Editor (fork of playcanvas/supersplat)
- **splat-transform/** — CLI tool and library for processing and conversion (fork of playcanvas/splat-transform)
- **supersplat-viewer/** — High-performance viewer (fork of playcanvas/supersplat-viewer)

## Cog GUI (planned / integration point)

In the SuperSplat editor, a cog icon in the corner opens a panel with:

- **Import / Convert**: Interface to splat-transform backend for Scaniverse (SPZ/PLY) and Polycam (PLY) files.
- **Viewer**: Direct link to supersplat-viewer.
- **Space / Sink**: Share / host options.

### Scaniverse / Polycam support

- Scaniverse exports: `.spz` or `.ply`
- Polycam exports: `.ply` (select Splat PLY)

Use splat-transform CLI or library for conversion to SOG, compressed PLY, etc.

## Structure

```
DeSplat/
├── supersplat/          # Editor
├── splat-transform/     # Backend converter
└── supersplat-viewer/   # Viewer
```

Original upstream: PlayCanvas. Forks maintained under NicDeSantis.
