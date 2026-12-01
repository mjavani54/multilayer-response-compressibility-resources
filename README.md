# Response compressibility and learning requirements in multilayer optical surrogates

This repository accompanies the working manuscript *Response Compressibility and Accuracy-Dependent Learning Requirements for Multilayer Optical Surrogates*. It contains code, recorded computational results, tables, and figures for the present study. The large input datasets are distributed as nine numbered files attached to the [v1.0.0 data release](https://github.com/mjavani54/multilayer-response-compressibility-resources/releases/tag/v1.0.0). The earlier [nanophotonic response-manifold repository](https://github.com/mjavani54/nanophotonic-response-manifold-learning-resources) documents a different calculation and should be retained for its own provenance.

## What was measured

The study compares autoencoder reconstruction thresholds and forward-surrogate learning curves for nominal 8–20-layer SiO₂/TiO₂ structures. On the tested grid, the autoencoder bottlenecks first reaching mean held-out R² ≥ 0.99 are 6, 7, 9, 12, 14, 20, and 30 for the seven layer classes. The corresponding first tested forward-training sizes reaching mean test R² ≥ 0.99 are 1,000, 1,000, 2,000, 4,000, 10,000, 15,000, and 25,000. A separate 20-layer learning curve first reaches 0.99, 0.995, and 0.999 at 30,000, 50,000, and 75,000 training examples. Spectral-window comparisons on two 20-layer design ensembles move the first passing autoencoder bottleneck from 10 to 30 when the frequency window is widened.

These are **first passing points on tested grids**, not interpolated minima or universal scaling laws. The seven layer classes have identical rank order for layer count and compression descriptors; the results do not isolate an independent predictive effect of compression. The 20-layer value of 30 is an operational reconstruction threshold, not a measurement of physical manifold dimension.

The numerical target uses nominal constant relative permittivities εᵣ(SiO₂) = 2.1316 and εᵣ(TiO₂) = 5.913, 200 frequency points, and field-transmission magnitude |t|. The calculation propagates through N−1 of N stored thicknesses and treats material N as the exit medium. It should not be described as finite-stack power transmittance into air.

## Repository contents

| Location | Contents |
|---|---|
| `source/` | Preserved generator, analysis, and training-code snapshot, with its own checksum manifest. |
| `records/` | Recorded fit archives, per-seed and summary CSVs, experiment metadata, and diagnostics. |
| `tables/` and `figures/` | Manuscript-aligned tables and six figures. |
| `scripts/` | Data restoration, integrity checking, and selected data-reconstruction scripts. |
| `docs/` | Data identity, verification boundaries, numerical methods, and interpretation. |

## Get and verify the data

1. Clone this repository from `main`. Record the commit ID with `git rev-parse HEAD` so you can identify the exact code snapshot used.
2. Download **all nine** `JMO_New_Run_Data_part_01_of_09.zip` through `JMO_New_Run_Data_part_09_of_09.zip` files from the [v1.0.0 release assets](https://github.com/mjavani54/multilayer-response-compressibility-resources/releases/tag/v1.0.0) into one directory. Keep their filenames and ZIP contents unchanged. The expected file sizes and SHA-256 digests are in [`docs/DATA_PARTS.json`](docs/DATA_PARTS.json).
3. From the repository root, run:

```bash
python3 scripts/verify_package.py
python3 scripts/restore_data.py "/absolute/path/to/nine_parts" "/absolute/path/to/restored_output"
python3 scripts/verify_package.py --data "/absolute/path/to/restored_output/JMO_Data_Assets"
```

The restoration script checks every part, reconstructs `JMO_New_Run_Data_Bundle.zip`, and extracts `JMO_Data_Assets/`. The second verification command checks the extracted asset manifest and specified recorded identities. For model reruns, install the dependencies in [`source/requirements.txt`](source/requirements.txt) and follow [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md). Hundreds of neural fits are **not** rerun by the checks above.

**Version note:** GitHub's automatically generated “Source code” ZIP/TAR for `v1.0.0` points to the initial commit, before `.gitignore` and `.gitattributes` were added. That tagged source archive lacks `.gitignore`, although its `CHECKSUMS.sha256` lists it, and therefore cannot pass `scripts/verify_package.py` as distributed. Use the current `main` checkout for the commands above until a later code tag is published. The nine `v1.0.0` data assets are separate from GitHub's generated source archive. GitHub currently reports sizes and SHA-256 digests for those assets that match `docs/DATA_PARTS.json`; a full clean public download and restoration of the published assets should still be run and documented.

## Provenance and limits

Three augmented response NPZs and six primary design/response CSV members match hashes recorded for the present run byte for byte. The primary 50,000-design and separate 20-layer 200,000-design ZIP containers were reconstructed from the source designs because the original containers were unavailable; their overall hashes differ from the originals. Four spectral-array PCA diagnostics match their recorded values, but original byte-level hashes for those arrays were unavailable. See [`docs/DATA_ASSETS.md`](docs/DATA_ASSETS.md) and [`docs/VALIDATION_REPORT.md`](docs/VALIDATION_REPORT.md) for the exact verification boundary. Matching digests for release parts establish upload integrity relative to the manifest, not byte identity of every reconstructed response with an unavailable original.

The article is a working manuscript; this repository does not imply peer review or acceptance. When citing the numerical results, distinguish the present-study release and code commit from the earlier repository's different response model.
