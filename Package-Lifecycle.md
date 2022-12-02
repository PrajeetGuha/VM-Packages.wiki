Below is a summary of a package's lifecycle from source code to tool installation:

1. Package source code committed
2. Package built and pushed to MyGet repository
   - A built package is a `.nupkg` file that's essentially a ZIP file of the package source code
   - GitHub actions will perform building/pushing to MyGet; however, repo admins may need to manually build/push packages occasionally
3. User runs installation script for:
   - [FLARE VM](https://github.com/mandiant/flare-vm)
   - [CommandoVM](https://github.com/mandiant/commando-vm)
   - [ThreatPursuit VM](https://github.com/mandiant/ThreatPursuit-VM)
4. Installation script downloads built package (aka `.nupkg` file) from MyGet
   - The installation script contains a list of packages to install (e.g., [packages.json](https://github.com/mandiant/flare-vm/blob/master/flarevm.installer.flare/tools/packages.json))
5. Installation script installs the package which in turn performs the actions below:
   - Package contains a tool's URL link
   - Package downloads and installs tool to the User's system
