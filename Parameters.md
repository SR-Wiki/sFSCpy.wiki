# Parameters and defaults — Python

Python entry-point names use **snake_case**, and spacing is always in **nm**. The two public FRC/FSC cutoffs are `'1/7 hard threshold'` and `'3-sigma'`.

| Feature | Parameter | Default |
| --- | --- | --- |
| sFRC | `pixel_size` | Required (scalar or `[y,x]` nm) |
| sFRC | `single_frame` | `True` |
| sFRC | `threshold` | `'1/7 hard threshold'` |
| sFRC | `batch_processing` / `plot` | `True` / `True` |
| sFSC | `pixel_size` | Required (`[z,y,x]` nm) |
| sFSC | `single_frame` / `z_sampling` | `True` / `False` |
| sFSC | `low_angle`, `high_angle`, `num_cones` | `15`, `60`, `5` (degrees) |
| sFSC | `xy_mode` / `plot_fitting_curve` | `'slice'` / `False` |
| sFRC, sFSC | `mean_filter_width` | `3` |
| srFRC | `block_size`, `skip` | `64`, `2` |
| srFRC | `threshold` | `'3-sigma'` |
| srFRC | `adaptive_background` / `monitor_change` | `True` / `False` |
| srFRC | `background_threshold` / `patch_size` | `30` / `64` |
| srFRC | `parallel` / `batch_processing` | `True` / `True` |

`monitor_change` disables batch and compares background choices for the first image/pair. Python plots only the first frame/pair even when all are processed. Data readers must preserve `(T,Y,X)` versus `(Z,Y,X)` as appropriate.

For the exact options and returned types see [advancedParameters.md](https://github.com/SR-Wiki/srFRCpy/blob/main/docs/advancedParameters.md) and the entry-point docstrings in `src/`.

---

[Wiki home](https://github.com/SR-Wiki/srFRCpy/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCpy)
