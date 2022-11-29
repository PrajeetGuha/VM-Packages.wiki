Below are some common issues we've experienced when creating packages and various workarounds.

# Install-BinFile Fails
`Install-BinFile` is known to fail if the command has spaces in it. See issue below.
- https://github.com/chocolatey/choco/issues/1273

## Workaround
```PowerShell
$launcher = Join-Path ${Env:ChocolateyInstall} 'bin\JavaProgram.exe'
$JavaExe = Join-Path ${Env:ProgramData} 'Oracle\Java\javapath\javaw.exe'
$sg = Join-Path ${Env:ChocolateyInstall} 'tools\shimgen.exe'

& $sg -o $launcher -p $JavaExe -c "-jar '$JarFilePath'" --gui
```

# Chocolatey
## Troubleshooting Links
- https://docs.chocolatey.org/en-us/troubleshooting#the-request-was-aborted-could-not-create-ssltls-secure-channel
- https://docs.chocolatey.org/en-us/troubleshooting#powershell-output-stops
- https://docs.chocolatey.org/en-us/troubleshooting#package-not-installed.the-package-was-not-found-with-the-sources-listed
- https://docs.chocolatey.org/en-us/troubleshooting#im-getting-a-403-unauthorized-issue-when-attempting-to-use-the-community-package-repository
