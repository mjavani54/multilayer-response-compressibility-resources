# Response compressibility and learning requirements in multilayer optical surrogates

Data, code, and recorded fits for the working manuscript *Response Compressibility and Accuracy-Dependent Learning Requirements for Multilayer Optical Surrogates* by Mohammad H. Javani.

The study models normal-incidence field-transmission magnitude `|t|` for nominal 8-, 10-, 12-, 14-, 16-, 18-, and 20-layer SiO₂/TiO₂ designs. Its numerical target uses 200 frequency samples, constant relative permittivities εᵣ(SiO₂) = 2.1316 and εᵣ(TiO₂) = 5.913, and the first `N−1` of `N` stored thicknesses; material `N` acts as the exit medium. This is an idealized response calculation, not power transmittance through a closed finite stack into air.

## Which versions to use

- **Code and recorded results:** Git commit `9fc50c6ad4c1759e718f64abecec92776c424acb` on `main` is the snapshot cited in the manuscript.
- **Large input data:** The nine `JMO_New_Run_Data_part_01_of_09.zip` through `JMO_New_Run_Data_part_09_of_09.zip` files are attached to the [v1.0.0 data release](https://github.com/mjavani54/multilayer-response-compressibility-resources/releases/tag/v1.0.0). Expected sizes and SHA-256 digests are in [`docs/DATA_PARTS.json`](docs/DATA_PARTS.json).

The `v1.0.0` tag points to an earlier **source-code** commit. GitHub's automatically generated “Source code (zip)” and “Source code (tar.gz)” for that tag lack a file required by that older snapshot's checksum manifest. They are not the code snapshot cited in the manuscript. Use the pinned commit above for code and the nine *separately uploaded* release assets for data. Do not move or overwrite the published data tag to make its source archive appear current.

## Restore and verify

1. Clone the repository and check out the manuscript's code snapshot:

   ```bash
   git clone https://github.com/mjavani54/multilayer-response-compressibility-resources.git
   cd multilayer-response-compressibility-resources
   git checkout --detach 9fc50c6ad4c1759e718f64abecec92776c424acb
   ```

2. Set up a Python environment with the packages listed in `source/requirements.txt`:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r source/requirements.txt
   ```

3. Download **all nine numbered data ZIP parts** from the [v1.0.0 release page](https://github.com/mjavani54/multilayer-response-compressibility-resources/releases/tag/v1.0.0) into one new directory. Keep the filenames and ZIP wrappers intact. Do not unpack or rename individual parts. Allow several gigabytes of free space for the parts, rebuilt bundle, and extracted files.

4. Run the checks from the repository root, using a fresh output directory:

   ```bash
   python scripts/verify_package.py
   python scripts/restore_data.py "/absolute/path/to/nine_parts" "/absolute/path/to/restored_output"
   python scripts/verify_package.py --data "/absolute/path/to/restored_output/JMO_Data_Assets"
   ```

The restoration script checks each part's size and SHA-256 digest, rebuilds `JMO_New_Run_Data_Bundle.zip`, checks the full-bundle digest, and extracts `JMO_Data_Assets/`. The last command verifies the released asset manifest and the specific identities described below. It does **not** rerun hundreds of neural-network fits. If a command fails, retain its error and do not relabel or substitute a different dataset.

## What the repository contains

| Path | Contents |
| --- | --- |
| `source/` | Preserved response generator, training and analysis scripts, and dependency list. |
| `records/` | Recorded fit archives, per-seed scores, summaries, metadata, and diagnostics. |
| `tables/`, `figures/` | Tables and the six numerical figures associated with the manuscript. |
| `scripts/` | Restoration, verification, and selected data-reconstruction utilities. |
| `docs/` | Data inventories, numerical methods, provenance, and validation limits. |

For longer reruns, consult [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md). Its commands distinguish checking the supplied records from retraining models.

## Data identity and interpretation

The primary 50,000-design ZIP and separate 20-layer 200,000-design ZIP were rebuilt from archived design arrays using the documented generator because their original ZIP containers were unavailable. Their overall ZIP hashes therefore differ from the hashes retained in the original run metadata. Six primary 14-/16-/18-layer design and response CSV members and three augmented response NPZ files match recorded run hashes byte for byte. The four reconstructed spectral-window arrays match recorded PCA diagnostics, but original byte-level hashes for those arrays were unavailable. These checks do not establish byte identity for every response in the rebuilt datasets. The original run metadata remains unchanged; see [`docs/DATA_ASSETS.md`](docs/DATA_ASSETS.md) and [`docs/VALIDATION_REPORT.md`](docs/VALIDATION_REPORT.md).

The reported resource values are first passing points on specific architecture, data-size, spectral-window, and accuracy grids. Layer count and compression measures order these seven classes identically, so the data do not isolate an independent predictive effect of compression or establish a universal sample-complexity law. The 20-layer autoencoder width of 30 is an operational reconstruction threshold, not a physical manifold dimension.

The presence of release assets and matching GitHub-reported digests is not a record of a fresh public download and restoration. Perform the three commands above from a clean clone and downloaded parts before representing the complete public workflow as independently tested.
