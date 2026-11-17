# Reproducibility and reporting

## Accompanying manuscript

**Single-acquisition estimation of anisotropic 3D resolution in super-resolution fluorescence microscopy** (publication details pending).

The manuscript discusses the limitations of comparing separate acquisitions, directional anisotropy, paraxial artifacts, and resolution-guided image processing. Software-specific instructions in this Wiki are based on the repository's implementation and documentation and may differ in optional controls.

## Example data and demos

The repository examples use shared datasets from [srFRCj releases](https://github.com/SR-Wiki/srFRCj/releases/download/v1.0/example_data.zip). Use the version of the dataset and demo that matches the version of the code being tested. The manuscripts' images and figure panels are not necessarily included in the minimal release archive.

## Essential metadata for a reproducible result

| Category | Record |
| --- | --- |
| Software | Git commit/tag, language/runtime, operating system |
| Input | Source image or volume and preprocessing; full shape and axis order |
| Calibration | Original XY/Z spacing and physical units |
| Estimator | sFRC, sFSC/DRI or srFRC; single-acquisition or paired mode |
| Threshold | 1/7 or 3-sigma; extrapolation status where available |
| 3D analysis | `low_angle`, `high_angle`, `num_cones`, Z sampling, and `E_DRI` |
| Local maps | Block size, skip, background threshold, batch/monitor mode |
| Results | Original numeric values and warnings, not only RGB screenshots |

## Cross-language comparison

Use the **MATLAB implementation as the numerical reference** when investigating discrepancies, as described in the project documentation. First reconcile axis order, input units and explicit versus dialog-derived calibration, then threshold/correction configuration and preprocessing. Runtime comparisons are meaningful only with documented hardware and equivalent computation settings.

## Links

- [MATLAB repository](https://github.com/SR-Wiki/srFRCm)
- [Python repository](https://github.com/SR-Wiki/srFRCpy)
- [Fiji/ImageJ repository](https://github.com/SR-Wiki/srFRCj)

## Citation and licensing

Use the manuscript's final bibliographic information after publication. Consult the **repository LICENSE and README** for the applicable software and non-commercial-use statements before redistributing or modifying code. Do not infer a license or a manuscript DOI from this Wiki.

---

[Wiki home](https://github.com/SR-Wiki/srFRCpy/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCpy)
