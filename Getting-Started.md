# Getting started — Python

This guide is for **srFRCpy**, whose public functions operate on NumPy arrays. Pixel/voxel spacing is **explicitly supplied by the caller** and is **not** automatically read from Fiji *Image Properties* or TIFF metadata.

## Installation

Tested environment in the current README: **Windows 10, Python 3.10.0**. The documented package ranges include **NumPy `>=2.0,<2.3`**, SciPy `>=1.14,<1.16`, scikit-image `>=0.24,<0.26`, and Matplotlib `>=3.9,<3.11`. Use the complete project `requirements.txt` for the other dependencies rather than installing only NumPy.

```bash
git clone https://github.com/SR-Wiki/srFRCpy.git
cd srFRCpy
conda create -n srFRC python=3.10
conda activate srFRC
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For the included notebooks, use JupyterLab or VS Code:

```bash
python -m pip install jupyterlab ipykernel
jupyter lab
```

**Do not** run `.ipynb` files via `python demos/example.ipynb`; they are Jupyter notebooks.

## Input shapes and units

| Analysis | NumPy shape | Spacing |
| --- | --- | --- |
| sFRC, srFRC single 2D image | `(Y,X)` | `pixel_size` in **nm** |
| sFRC, srFRC 2D stack | `(T,Y,X)` by default | Original XY spacing in **nm** |
| sFSC 3D volume | `(Z,Y,X)` | `pixel_size=[z,y,x]` in **nm** |

The actual spacing must be entered for **each dataset**. A value such as `25` or `[100,25,25]` below is illustrative, not a default for your images.

## Minimal quick start

```python
from tifffile import imread
from src.sFRC import sFRC
from src.sFSC import sFSC
from src.srFRC import RollingFourierRingCorrelation

image = imread("image.tif")  # (Y,X)
frc = sFRC(image, pixel_size=25, single_frame=True)
print(frc.summary)

volume = imread("volume.tif")  # verify (Z,Y,X)
sc = sFSC(volume, pixel_size=[100, 25, 25], single_frame=True)
print(sc.summary)

rolling = RollingFourierRingCorrelation(pixel_size=25, parallel=False)
rolling.execute(image)
resolution_map = rolling.get_rfrc_map()
```

Replace `image.tif`, `volume.tif` and the spacing values with your own data. Use `parallel=False` for a simple serial first test of local maps. This is a demonstration of entry points, not a validation of arbitrary TIFF axis metadata.

## Included notebooks and sample data

The repository `demos/` directory contains `sFRC_demo.ipynb`, `sFSC_demo.ipynb`, and `srFRC_demo.ipynb`. Download the [shared example data](https://github.com/SR-Wiki/srFRCj/releases/download/v1.0/example_data.zip), extract it into `example_data/` in the repository root, and adjust notebook paths and spacing. Numerical functions themselves do **not** save result files; notebook export cells handle that.

For the complete options see the repository [advanced parameter documentation](https://github.com/SR-Wiki/srFRCpy/blob/main/docs/advancedParameters.md).

---

[Wiki home](https://github.com/SR-Wiki/srFRCpy/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCpy)
