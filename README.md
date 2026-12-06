# Rice Mill ERP — Public Releases

This repository hosts **compiled Windows installers** (`Rice Mill ERP-Setup-*.exe`, `.blockmap`, and `latest.yml`) for **Rice Mill ERP** auto-updates via `electron-updater`.

Source code is maintained in a separate private repository.

## How to Publish a New Release
1. Build the installer in `d:\personal\rice-erp`: `npm.cmd run dist`
2. Open **Releases → Draft a new release** in this GitHub repository.
3. Set the tag to `vX.Y.Z` (matching `package.json`).
4. Attach `Rice Mill ERP-Setup-X.Y.Z.exe`, `Rice Mill ERP-Setup-X.Y.Z.exe.blockmap`, and `latest.yml` from `release-assets/` (or `d:\personal\rice-erp\dist\`).
5. Click **Publish release**.
