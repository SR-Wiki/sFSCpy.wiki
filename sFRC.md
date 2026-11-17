# sFRC — single-image 2D FRC

The Python `sFRC()` entry point provides a global 2D FRC resolution estimate from an individual image or an image stack.

## Example

```python
from tifffile import imread
from src.sFRC import sFRC

image = imread('image.tif')
result = sFRC(image, pixel_size=25, single_frame=True,
              threshold='1/7 hard threshold', plot=True)
print(result.summary)
```

`pixel_size` is the original XY sampling in **nm**, a scalar or `[y,x]` array; it is required. `image` should be `(Y,X)`. With a 2D stack, default layout is `(T,Y,X)`; set `stack_axis=2` for `(Y,X,T)`.

## Paired input and stacks

```python
# Match two separately acquired images:
paired = sFRC(image1, im2=image2, pixel_size=25,
              single_frame=False)

# Or compare each adjacent pair in a stack:
all_pairs = sFRC(stack, pixel_size=25,
                 single_frame=False, batch_processing=True)
```

With N input frames, batch single-frame analysis yields N estimates; adjacent-pair mode yields N−1 when a second stack is not provided. `batch_processing=False` analyzes **only the first** available frame/pair. Plotting previews **only the first** frame/pair regardless of Batch.

## Key settings

| Parameter | Default | Notes |
| --- | --- | --- |
| `pixel_size` | Required | Original XY spacing in nm |
| `single_frame` | `True` | Diagonal complementary pair or external/across-frame pairing |
| `threshold` | `1/7 hard threshold` | Also supports `3-sigma` |
| `mean_filter_width` | `3` | Smoothing width in frequency bins |
| `batch_processing` | `True` | Compute all frames/pairs |
| `motion_correction` | `False` | Optional alignment in paired mode |
| `plot` | `True` | First result only; suppress with `False` |

## Output and validity

The function returns a `FourierCorrelationData` object or a list of objects. The `.summary` dictionary includes the frame label, selected threshold, extrapolation status and `resolution_nm`. A valid **measured** crossing is preferred; fixed-threshold extrapolation is attempted only when necessary, and not for 3-sigma. Diagonal resampling requires sufficiently dense raw-image sampling. This function does not itself export files; notebooks perform optional saving.

---

[Wiki home](https://github.com/SR-Wiki/srFRCpy/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCpy)
