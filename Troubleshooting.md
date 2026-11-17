# Troubleshooting — Python

## Import error or incompatible NumPy

Create a dedicated Python 3.10 environment and install the repository `requirements.txt`. The documented dependency set **requires NumPy 2.x** and matched versions of SciPy, scikit-image and Matplotlib. Do not independently downgrade NumPy to 1.26 while keeping source code that uses `np.asin`. Check the active interpreter and environment when working in a Jupyter notebook.

## No measurable cutoff / `NaN`

Verify the physical nm pixel/voxel spacing, the input dimensionality and SNR. A strict threshold may not be crossed. The fixed 1/7 curve extrapolation is a model estimate; 3-sigma is not automatically extrapolated.

## Incorrect anisotropic resolution

Check the `(Z,Y,X)` volume axes and `[z,y,x]` spacing first. Review `E_DRI`, cutoff curves, fitting angles, and optional manual `z_sampling=True` comparison. A good fit does not guarantee an unbiased axial estimate.

## srFRC very slow or memory-intensive

Use a representative crop for debugging; compare `parallel=False` and parallel execution, and increase `skip` cautiously. A smaller block or larger skip changes the local sampling trade-off. Do not substitute an interpolated map for native-grid statistics.

## Only one plot appears in a stack batch

This is intended: batch computation retains all numerical frames/pairs but previews only the **first**. Inspect returned objects and demo-generated outputs for the full batch.

## Multiple results from background monitoring

`monitor_change=True` compares several background settings and disables Batch. Use the returned map groups and their absolute background thresholds; a zero pixel is not a 0 nm resolution measurement.

## Notebook fails when run with `python` command

Open `.ipynb` with JupyterLab or VS Code and select the correct environment. Notebook files are not regular executable `.py` files.

---

[Wiki home](https://github.com/SR-Wiki/srFRCpy/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCpy)
