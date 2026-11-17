# srFRC — spatially resolved 2D maps

The `RollingFourierRingCorrelation` class performs local FRC on moving windows and returns maps in **nm**.

## Quick start

```python
from tifffile import imread
from src.srFRC import RollingFourierRingCorrelation

image = imread('image.tif')
rf = RollingFourierRingCorrelation(
    pixel_size=25, block_size=64, skip=2,
    threshold='3-sigma', adaptive_background=True,
    parallel=False, plot=True)
rf.execute(image)
resolution_map_nm = rf.get_rfrc_map()
print(rf.metrics)
```

Use the **original acquisition** pixel size in nm. Set `parallel=True` if the multiprocessing backend is configured and appropriate for your environment.

## Main settings

| Parameter | Default | Description |
| --- | --- | --- |
| `block_size` | `64` | Window side, rounded up to even pixels |
| `skip` | `2` | Step between rolling positions |
| `threshold` | `3-sigma` | Alternative 1/7 hard threshold |
| `adaptive_background` | `True` | Automatic Otsu-derived background mask |
| `monitor_change` | `False` | Compare three background settings on first frame/pair; Batch disabled |
| `background_threshold` | `30` | Manual 0–255 threshold when both automatic/monitor are OFF |
| `parallel` | `True` | Multiprocessing patches; `patch_size=64` by default |
| `single_frame` | `True` | Complementary pair; `False` uses acquired frames |
| `batch_processing` | `True` | Calculate all frames/pairs |
| `plot` | `True` | Preview first frame/pair only |

The public correlation thresholds are 1/7 and 3-sigma. Calibrated internal sigma fallback criteria, where necessary, are implementation details rather than additional public threshold choices.

## Monitoring and maps

With `monitor_change=True`, automatic batching is switched off and different Otsu coefficients are compared **for the first frame/pair**; individual background groups remain accessible as maps and summaries. No need to change hidden Otsu multipliers in ordinary use.

For a stack `(T,Y,X)`, Batch ON analyzes all frames or adjacent pairs. `get_rfrc_map()` returns a numeric map, a stack of numeric maps, or (in monitor mode) a mapping of background groups. A zero map value is not 0 nm resolution; it indicates masked background or unavailable local resolution.

**Important:** Summary mean/min/max are computed on the cleaned **native rolling grid before upsampling**. A mean recomputed from the final interpolated map may differ. The numerical function does not automatically write TIFF/CSV files; use `demos/srFRC_demo.ipynb` for exports.

---

[Wiki home](https://github.com/SR-Wiki/srFRCpy/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCpy)
