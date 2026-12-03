# ArteryX

ArteryX processes vessel masks and MRA volumes and provides interactive graph labeling, 3D visualization, and artery feature exports.

[Download ArteryX from Releases](https://github.com/abrarfaiyaz/arteryx-releases/releases)

| Archive | Platform |
| --- | --- |
| `arteryx-*-linux-x86_64.tar.gz` | 64-bit Linux on x86, built for glibc 2.17 or later |
| `arteryx-*-macos-arm64.tar.gz` | macOS on Apple Silicon, with compatible Homebrew VTK and JSONCPP libraries |

Extract the archive, open a terminal in the extracted directory, and run `./bin/arteryx --version`. Open `USER_GUIDE.html` for setup and usage. Interactive viewing needs a graphical desktop. Install FSL separately if your workflow uses BET2.

Each release provides `SHA256SUMS` for verifying the downloads. The downloadable archives contain the binaries, browser viewer, documentation, and example script.

The included TB001 example uses a scan from the [TopBrain Challenge Data Release](https://doi.org/10.5281/zenodo.16623496), credited to the TopBrain Challenge Organizers. It is available for non-commercial use with attribution. Commercial use requires the data owner's prior permission. See `examples/TOPBRAIN_DATA.md` in the package for details.
