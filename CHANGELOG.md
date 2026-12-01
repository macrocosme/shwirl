# Changelog

All notable changes to shwirl are recorded here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-01

The 2017 application revived for current Python, Qt, VisPy and NumPy.

### Added
- **Robust FITS loading:** plain and gzipped (`.fits.gz`) files; the data are found in
  whichever HDU holds them; length-1 axes (e.g. Stokes) are dropped; 2D images
  render as a one-slice volume; cubes with more than three axes open an
  axis-selection dialog ("Select axes…" re-opens it). Truncated or corrupt files
  give a clear error message instead of a traceback.
- **Dynamic-range stretches** for the transfer functions: linear, logarithmic,
  square root, asinh and power (after Rector et al. 2007).
- **Python API** (`from shwirl import Renderer, demo_cube`): render cubes offscreen to
  numpy images, save PNGs, make GIF/MP4 fly-around movies, and explore them in
  Jupyter with an ipywidgets panel or a live `jupyter_rfb` canvas.
  Example notebook: `examples/shwirl_api_demo.ipynb`.
- New extras: `[notebook]` (ipywidgets, imageio), `[filterbank]` (blimpy, for
  SigProc `.fil` files), `[dev]` (pytest, ruff).
- Test suite and continuous integration (ruff + pytest on Linux and macOS,
  Python 3.10–3.12).

### Changed
- Requires Python ≥ 3.10. GUI ported from PyQt5 to **PySide6** (Qt6).
- VisPy is now an ordinary dependency (`vispy>=0.16`) instead of a bundled fork.
- `blimpy` is optional and only imported when a `.fil` file is opened.
- Packaging moved from `setup.py` to `pyproject.toml`.
- 3D annotation simplified to the cube outline plus a small orientation triad; the
  numeric axis ranges are shown in an info panel in the lower-right corner.
- Colorbar keeps in step with the volume colormap and shows large values as short
  numbers with a `×10ⁿ` factor in its label.

### Fixed
- Real FITS cubes failed to render under NumPy 2 (removed `np.int`; big-endian data).
- Texture-based colormaps (e.g. `hsl`) gave a blank canvas on macOS because the
  colormap lookup texture was not bound.
- The first frame rendered with an undefined stretch.
- `shwirl` console entry point was broken.
- Jupyter kernel crash when widget events arrived on a different thread from the
  GL context (JupyterLab 4.6 / ipykernel 7).

[Unreleased]: https://github.com/macrocosme/shwirl/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/macrocosme/shwirl/releases/tag/v0.2.0
