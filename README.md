# ArteryX 1.6

ArteryX analyzes vessel masks and MR angiography (MRA) volumes. The shell can calculate vessel diameters, extract centerlines, label artery graphs in a browser, and export artery features as CSV.

## Download

| Platform | v1.6 download | Minimum requirement |
| --- | --- | --- |
| Linux x86_64 | [Download the cluster-compatible Linux archive](https://github.com/abrarfaiyaz/arteryx-releases/releases/download/v1.6/arteryx-1.6-linux-x86_64.tar.gz) | **glibc 2.17 or later** on x86_64 |
| macOS Apple Silicon | [Download the bundled macOS archive](https://github.com/abrarfaiyaz/arteryx-releases/releases/download/v1.6/arteryx-1.6-macos-arm64.tar.gz) | **macOS 15.0 or later** on Apple Silicon |
| macOS Intel | [Download the bundled Intel archive](https://github.com/abrarfaiyaz/arteryx-releases/releases/download/v1.6/arteryx-1.6-macos-x86_64.tar.gz) | **macOS 15.0 or later** on Intel |

All three archives include their runtime libraries in `lib/`. Linux prioritizes those libraries over compiler-module paths. Both Mac archives include VTK and JSONCPP so it can run without Homebrew. On Linux, run `getconf GNU_LIBC_VERSION` to check your system’s glibc version.

The interactive viewers need a graphical desktop, a browser, and working OpenGL drivers. Install [FSL](https://fsl.fmrib.ox.ac.uk/fsl/docs/install/index.html) separately for the TB001 tutorial, which uses BET2.

GitHub’s automatically generated **Source code** downloads contain the public README from the release tag. Use the platform archives above to install ArteryX. [Release page](https://github.com/abrarfaiyaz/arteryx-releases/releases/tag/v1.6)

## Install and start

Save the [SHA256SUMS file](https://github.com/abrarfaiyaz/arteryx-releases/releases/download/v1.6/SHA256SUMS) alongside the archive. Open Terminal in that download folder before extracting the archive.

### macOS

Verify your download. Continue when the filename for your Mac archive is reported as `OK`.

```sh
shasum -a 256 -c --ignore-missing SHA256SUMS
```

Extract the archive for your Mac and enter the extracted folder.

**Apple Silicon**

```sh
tar -xzf arteryx-1.6-macos-arm64.tar.gz
cd arteryx-1.6-macos-arm64
```

**Intel**

```sh
tar -xzf arteryx-1.6-macos-x86_64.tar.gz
cd arteryx-1.6-macos-x86_64
```

Keep `bin/` and `lib/` together. From the extracted folder, run `./bin/arteryx --version` to check that ArteryX starts.

If macOS shows **Not Opened** for `arteryx` or a bundled `.dylib`, click **Done**. For a verified download, run the following from the extracted folder to clear quarantine for this copy’s executable and libraries. Gatekeeper stays enabled system-wide.

```sh
xattr -dr com.apple.quarantine ./bin ./lib
./bin/arteryx --version
```

If you already moved a file to the Trash, re-extract the verified archive first. Once the version prints, start the shell with `./bin/arteryx`.

### Linux x86_64

```sh
grep -F '  arteryx-1.6-linux-x86_64.tar.gz' SHA256SUMS | sha256sum -c -
tar -xzf arteryx-1.6-linux-x86_64.tar.gz
cd arteryx-1.6-linux-x86_64
./bin/arteryx --version
```

If an older Linux download reports `GLIBCXX_… not found` on a cluster, try `env -u LD_LIBRARY_PATH ./bin/arteryx --version` to diagnose a compiler-module conflict. The Linux archive linked above prioritizes its bundled C++ runtime.

Keep the extracted directory layout intact. Start ArteryX with `./bin/arteryx` from the package directory. Enter `help` at the ArteryX prompt to see the available commands, or `exit` to close the shell.

## Tutorial 1 — Process the included TB001 scan

The package includes the original MRA for subject `TB001`, session `bsl`. The included script runs BET2 with a fractional intensity threshold of `0.02` and a vertical gradient of `0`. The first run uses BET2 to extract the brain, then segments vessels, calculates diameters, extracts centerlines, and builds an artery graph.

1. From the extracted package directory, start ArteryX. Replace `/path/to/fsl` with your installed FSL directory containing `bin/bet2`.

   ```sh
   export FSLDIR="/path/to/fsl"
   ./bin/arteryx
   ```

2. Enter this command at the **ArteryX prompt**.

   ```text
   run examples/full_TB001_bsl.arteryx
   ```

3. When the graph opens in the browser, choose **Node**, select a graph node, choose an anatomical landmark, and click **Set Label**. Feature extraction requires at least one `A1-A2_L` or `A1-A2_R` landmark. Use **Edge** to exclude an unwanted connection. Click **Apply to Session** to continue.
4. Inspect the colored traces in the 3D viewer. Drag to rotate, scroll to zoom, and use **Snapshot** to save an image. Use **Relabel** to reopen the browser editor, or **Close** to return to the shell.

Look in `output/TB001/bsl/` for the results.

| File | Contents |
| --- | --- |
| `TB001_bsl_ArteryX.csv` | Artery features |
| `TB001bsl_graph+guide_data.json` | Graph and MRA guide mesh |
| `TB001bsl_labeled_nodes_and_edges.json` | Applied labels and excluded edges |
| `sub-TB001_ses-bsl_mra_hmrf-em3.nii.gz` | Saved vessel segmentation |

To also save a copy in the BIDS acquisition, change `set save_to_bids false` to `set save_to_bids true` in `examples/full_TB001_bsl.arteryx`. Results will also appear in `examples/NIFTIBIDS/sub-TB001/ses-bsl/arteryx/`. The bundled guide covers this setting for script and batch runs.

Later runs restore the matching preparation checkpoint and open the latest applied labels or draft. Use **Save Draft** before canceling to keep unfinished work. Cancel returns to the shell. To process from scratch, run `run -f examples/full_TB001_bsl.arteryx`.

## Batch processing

Copy `examples/subjects.tsv` to list your acquisitions. Set the BET2, HMRF-EM, and ROI settings before running `batch prepare examples/subjects.tsv`. For each subject, use `prepare` and `label graph` to review and apply labels, then run `batch features examples/subjects.tsv`. Each batch writes a `results.jsonl` summary and a per-case log. The **Batch processing** section of the bundled `USER_GUIDE.html` shows the complete TB001 sequence, required manifest columns, and how to resume failed or unfinished cases.

## Tutorial 2 — Measure diameters from an existing vessel mask

Start in a fresh ArteryX session or run `clear` first. Use a 3D binary NIfTI mask with values of 0 and 1. At the ArteryX prompt, replace the path with your mask file.

```text
set subject MASK01
load binary_image "/path/to/vessels.nii.gz"
diameter
view overlay
save diameter "diameter.txt"
```

If the NIfTI header lacks usable spacing units, enter `set res 0.5 0.5 1.0` before `diameter`, using your mask’s actual voxel spacing in millimeters. Close the viewer to return to the prompt before saving. The export includes `diameter.txt.json` with grid and unit information. Use the MRA dataset workflow in Tutorial 1 for guide meshes, browser labeling, and artery feature exports.

## User guide and data attribution

Open `USER_GUIDE.html` from the extracted package for screenshots, the full command reference, and troubleshooting. If the labeling browser does not launch, open the local URL ArteryX prints while the command is running. If BET2 is missing, check that `FSLDIR` points to the directory above `bin/bet2`.

The TB001 MRA is from the TopBrain Challenge Organizers. The dataset permits non-commercial use with attribution. Commercial use requires prior permission from the data owner. See `examples/TOPBRAIN_DATA.md` in the package. [TopBrain Challenge Data Release](https://doi.org/10.5281/zenodo.16623496)
