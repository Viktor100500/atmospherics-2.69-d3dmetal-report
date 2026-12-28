# Atmospherics 2.69: D3DMetal shader issue and fix

In GAMMA on macOS via CrossOver and D3DMetal, Atmospherics 2.69 (including Hotfix 1) produces bright white and green sparkling pixels on terrain, wooden surfaces and objects, especially at night when moving the camera.

The patch replaces ddx_fine/ddy_fine-based neighbour reconstruction in atmos_bnc_quad (combine_1.ps) with explicit G-buffer reads. It preserves the lighting formula, material/depth/normal filtering and original MSAA implementation. Additional texture accesses may affect performance; Windows has not been tested.

At 11 nighttime control locations, the original produced 7,055 bright pixels; the fix produced 1. Reverting the patch produced 7,475, and reinstalling it produced 0. We propose this as an optional D3DMetal compatibility mode.

[Readable patch diff](cross-over.diff) | [Report archive with patch, technical details and original screenshots](Atmospherics-2.69-HF1-D3DMetal-report.zip)

Comparisons: original on the left, fix on the right. The image labels mean "before fix" and "with fix".

Ground: ![Ground comparison](Screenshot%202026-12-28%20at%2000.17.21.png)

By the campfire: ![Campfire comparison](Screenshot%202026-12-28%20at%2000.17.34.png)
