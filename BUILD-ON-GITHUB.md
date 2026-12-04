# Build NEXUS.exe on GitHub (no local .NET installation)

1. Sign in to GitHub and create a **new repository**. A private repository is fine.
2. Extract this ZIP on your PC.
3. Open the extracted `NEXUS` folder. Upload the **contents** of that folder to the repository (so `.github`, `src`, `tests`, and the project files are at the repository root). Make sure hidden files/folders are included, especially `.github`.
4. On GitHub, open the repository's **Actions** tab.
5. Select **Build NEXUS for Windows** in the left sidebar, then click **Run workflow**. (A push to `main` or `master` also starts a build.)
6. Wait for the workflow to finish. Open the successful run and scroll to **Artifacts**.
7. Download `NEXUS-windows-x64.zip`, extract it, and run `NEXUS.exe`.

The workflow builds on a Windows runner using the .NET 10 SDK, runs the included tests, and publishes a self-contained Windows x64 single-file executable.

Note: the source README says this is an early foundation/milestone and that the modules are not implemented yet. A successful build means the current app launches; it does not mean all planned NEXUS features are implemented.
