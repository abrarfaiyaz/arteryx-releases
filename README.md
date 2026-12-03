# ArteryX 1.5

ArteryX analyzes vessel masks and MR angiography (MRA) volumes. The shell can calculate vessel diameters, extract centerlines, label artery graphs in a browser, and export artery features as CSV.

## Download

| Platform | Package | Requirements |
| --- | --- | --- |
| Linux x86_64 | [Download the Linux archive](https://github.com/abrarfaiyaz/arteryx-releases/releases/download/v1.5/arteryx-1.5-linux-x86_64.tar.gz) | Built for glibc 2.17 or later. Runtime libraries ship in `lib/`. |
| macOS Apple Silicon | [Download the macOS archive](https://github.com/abrarfaiyaz/arteryx-releases/releases/download/v1.5/arteryx-1.5-macos-arm64.tar.gz) | macOS 15 or later, with compatible Homebrew VTK and JSONCPP libraries. See `BUILD_INFO.txt` for the build versions. |

The interactive viewers need a graphical desktop, a browser, and working OpenGL drivers. Install [FSL](https://fsl.fmrib.ox.ac.uk/fsl/docs/install/index.html) separately for the TB001 tutorial, which uses BET2.

GitHub’s automatically generated **Source code** downloads contain the public README from the release tag. Use the platform archives above to install ArteryX. [Release page](https://github.com/abrarfaiyaz/arteryx-releases/releases/tag/v1.5)

## Install and start

In a terminal, go to the directory containing the downloaded archive. Run the block for your platform.

**Linux x86_64**

```sh
tar -xzf arteryx-1.5-linux-x86_64.tar.gz
cd arteryx-1.5-linux-x86_64
./bin/arteryx --version
```

**macOS Apple Silicon**

```sh
brew install vtk jsoncpp
tar -xzf arteryx-1.5-macos-arm64.tar.gz
cd arteryx-1.5-macos-arm64
./bin/arteryx --version
```

If macOS reports `Library not loaded`, run `otool -L ./bin/arteryx` to see the required library paths. For example, this release expects `libvtkInteractionStyle.1.dylib`. Some VTK 9.7.2 installations use a different library filename, so check the paths as well as the version in `BUILD_INFO.txt`.

To verify a download, save [SHA256SUMS](https://github.com/abrarfaiyaz/arteryx-releases/releases/download/v1.5/SHA256SUMS) alongside the archive and run the matching command from that directory.

```sh
# Linux
grep '  arteryx-1.5-linux-x86_64.tar.gz$' SHA256SUMS | sha256sum -c -
# macOS
grep '  arteryx-1.5-macos-arm64.tar.gz$' SHA256SUMS | shasum -a 256 -c -
```

Keep the extracted directory layout intact. Start ArteryX with `./bin/arteryx` from the package directory. Enter `help` at the ArteryX prompt to see the available commands, or `exit` to close the shell.

## Tutorial 1 — Process the included TB001 scan

The package includes the original MRA for subject `TB001`, session `bsl`. The first run uses BET2 to extract the brain, then segments vessels, calculates diameters, extracts centerlines, and builds an artery graph.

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

Later runs reuse the BET2 brain image and mask when the input MRA and BET2 settings match. To reuse the vessel segmentation too, uncomment the example’s `load hmrf` line. To review saved annotations, uncomment `load labels` and keep `label graph`.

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
