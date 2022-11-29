FLARE VM uses Chocolatey. Read their documentation at https://docs.chocolatey.org/en-us/create/create-packages to learn more about the general package creation process.

# Packages
> Chocolatey packages are known as nupkg files, which is a compiled NuSpec or a fancy zip file that knows about package metadata (including dependencies and versioning). These packages are an enhanced NuGet package, they have additional metadata that is specific to Chocolatey. Chocolatey is also compatible with vanilla NuGet packages. A Chocolatey package can contain embedded software and/or automation scripts.
- https://docs.chocolatey.org/en-us/getting-started#what-are-chocolatey-packages

Packages consist of three main files:
1. `.nuspec` - package description in XML format
2. `chocolateyInstall.ps1` - PowerShell script to install a package
3. `chocolateyUninstall.ps1` - PowerShell script to uninstall a package
