# Common Issues
Below are some common issues we've experienced when creating packages and various workarounds.

## Install-BinFile Fails
`Install-BinFile` is known to fail if the command has spaces in it. See issue below.
- https://github.com/chocolatey/choco/issues/1273

#### Workaround
```PowerShell
$launcher = Join-Path ${Env:ChocolateyInstall} 'bin\JavaProgram.exe'
$JavaExe = Join-Path ${Env:ProgramData} 'Oracle\Java\javapath\javaw.exe'
$sg = Join-Path ${Env:ChocolateyInstall} 'tools\shimgen.exe'

& $sg -o $launcher -p $JavaExe -c "-jar '$JarFilePath'" --gui
```