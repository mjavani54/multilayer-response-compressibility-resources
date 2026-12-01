# Publish this study in a new repository

The suggested new public repository is `mjavani54/multilayer-response-compressibility-resources`. If you choose another name, run `python3 configure_new_repository.py OWNER/REPO` from the outer package before making the first commit. Keep the original `source/` snapshot unchanged; it retains provenance text from the earlier study.

## 1. Put the small repository files on GitHub

Create an **empty public** GitHub repository with the chosen name. Do not add a GitHub-generated README, license, or `.gitignore`; these are already in `repository/`. From this directory:

```bash
python3 scripts/verify_package.py
git init -b main
git add .
git commit -m "Publish multilayer optical surrogate study resources"
git remote add origin https://github.com/mjavani54/multilayer-response-compressibility-resources.git
git push -u origin main
```

If you changed the repository name, substitute its GitHub URL in the `git remote add` command. `CHECKSUMS.sha256` covers the new repository files; `source/CHECKSUMS.sha256` belongs to the preserved original code snapshot.

## 2. Verify the separately downloaded data parts

Obtain all nine `JMO_New_Run_Data_part_XX_of_09.zip` files from the private package index accompanying this kit. Keep these ZIPs together in one directory; do **not** extract the individual parts. Each of the first eight is about 200 MiB and the ninth about 15 MiB. `docs/DATA_PARTS.json` provides their exact SHA-256 values and the combined bundle hash.

```bash
PARTS_DIR="/absolute/path/to/all_nine_downloaded_parts"
RESTORED_DIR="/absolute/path/to/restored_output"
python3 scripts/restore_data.py "$PARTS_DIR" "$RESTORED_DIR"
python3 scripts/verify_package.py --data "$RESTORED_DIR/JMO_Data_Assets"
```

These checks validate the reconstructed bundle and the recorded run evidence. They do not rerun all neural fits or prove that every response array is byte-identical to an unavailable original ZIP. The exact limits are documented in `docs/DATA_ASSETS.md`.

## 3. Attach the nine parts to a new release

For the first release of this **new** repository, the suggested tag is `v1.0.0`. With GitHub CLI authenticated, from the repository root:

```bash
REPO="mjavani54/multilayer-response-compressibility-resources"
TAG="v1.0.0"
gh release create "$TAG" "$PARTS_DIR"/JMO_New_Run_Data_part_*.zip \
  --repo "$REPO" --target main --draft \
  --title "Present-study data and code" --notes-file RELEASE_NOTES_DRAFT.md
gh release view "$TAG" --repo "$REPO" --json isDraft,assets
```

Check that **all nine** correctly named assets appear. A draft release can be downloaded with the authorized account, but not anonymously. After you validate the uploaded assets and hashes while signed in, publish the release:

```bash
gh release edit "$TAG" --repo "$REPO" --draft=false
```

Then use a fresh unauthenticated environment to download **all nine** public asset URLs, run `scripts/restore_data.py` and `scripts/verify_package.py` on those downloads, and check the release URL. Do not cite the release in a manuscript until the public-download test succeeds. If publication or the test fails, fix the release and rerun the audit before updating the paper.

## 4. Update the article and Supporting Information

Replace the manuscript's bracketed author note and its historical release reference **only after** the new public release and data audit succeed. Use the exact new URL and tag in the article and SI. Do not claim that the reconstructed primary and separate 20-layer ZIPs were byte-verified against originals; see `docs/DATA_ASSETS.md` for the verified boundary. The old repository's v1.1.0 release is a different numerical study, and deleting its repository may break prior citations. The outer `MIGRATION_NOTES.md` gives the recommended approach.
