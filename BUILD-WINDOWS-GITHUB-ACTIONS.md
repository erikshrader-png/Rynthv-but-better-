# Build RynthV for Windows with GitHub Actions

This repository now includes `.github/workflows/windows-build.yml`. GitHub Actions
will build the Windows x64 editor and synthesis command-line tool on pushes,
pull requests, or when manually started.

## Run the build

1. Create a new GitHub repository (or open the repository where you keep RynthV).
2. Upload/push the contents of this project to the repository, including the
   `.github/workflows/windows-build.yml` file.
3. Open the repository's **Actions** tab.
4. Select **Windows build**. For a manual build, choose **Run workflow**.
   A push or pull request also starts the workflow automatically.
5. Wait for the `Build Windows x64` job to finish successfully.
6. Open that workflow run and download the artifact named
   **rynthv-windows-x64** from the Artifacts section.

The ZIP contains `rynthv.exe`, `rynthv-synth.exe` (if produced), `README.md`,
and `LICENSE`. The application icon and UI assets are embedded during compilation.

## Important

- This workflow builds the source code as supplied; it does not add new
  Synthesizer V 2 compatibility or Synthesizer V Studio 2.30 features.
- The project pins Rust `1.99.0` in `rust-toolchain.toml`; the workflow uses
  that exact version and the Windows MSVC target.
- A successful workflow run is required before there is a downloadable EXE.
- Voicebanks, dictionaries, and model-context files are not bundled.
