# sFSC and DRI — anisotropic 3D resolution

The Python `sFSC()` function estimates lateral and axial resolution for an input **`(Z,Y,X)`** volume. The axial value is inferred through **directional resolution inference (DRI)** from off-axis directional FSC cutoffs.

## Example

```python
from tifffile import imread
from src.sFSC import sFSC

volume = imread('volume.tif')  # verify Z,Y,X order
result = sFSC(volume, pixel_size=[100, 25, 25],
              single_frame=True, z_sampling=False,
              low_angle=15, high_angle=60, num_cones=5)
print(result.summary)
```

The `pixel_size` input is **`[z,y,x]` in nm**. Python angles are specified in **degrees**, measured upward from the XY plane. The values above are examples; use the actual acquisition spacing.

## Paired volume analysis

```python
paired = sFSC(volume1, im2=volume2, pixel_size=[100,25,25],
              single_frame=False)
```

Two inputs must be shape-matched. The `xy_mode` default is `'slice'`; `'3D'` can be considered for low-SNR datasets.

## DRI parameters and cautions

| Parameter | Default | Guidance |
| --- | --- | --- |
| `pixel_size` | Required | Original `[z,y,x]` spacing in nm |
| `single_frame` | `True` | Generate a complementary pair from one volume |
| `threshold` | `1/7 hard threshold` | Alternative: `3-sigma` |
| `low_angle` | `15` | Degrees; preferably **above 10°** |
| `high_angle` | `60` | Degrees; preferably **below 80°** |
| `num_cones` | `5` | At least 5 is recommended |
| `z_sampling` | `False` | Manual odd/even-plane comparison, not auto-enabled |
| `xy_mode` | `'slice'` | `'3D'` optional for low SNR |
| `plot_fitting_curve` | `False` | Display the extra DRI fitting curve |

The result includes a `.summary` with `lateral_resolution_nm`, `axial_resolution_nm`, and `E_DRI_percent`; further model information is available on the result object. `E_DRI` **grades fit consistency**, not experimental truth. If the axial number is implausibly optimistic, manually compare with `z_sampling=True`, inspect the directional crossings and review fitting angles. DRI directional extrapolation is attempted only if **all** directions lack usable measured crossings, and only for fixed 1/7.

The sFSC core does not write output files; use the demo notebook for optional exports.

---

[Wiki home](https://github.com/SR-Wiki/srFRCpy/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCpy)
