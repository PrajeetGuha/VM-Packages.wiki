# When to use `Out-Null`?
From [MSDN](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/out-null?view=powershell-7.1):

> The Out-Null cmdlet sends its output to NULL, in effect, removing it from the pipeline and preventing the output to be displayed at the screen.
If it data would be displayed in the console, pipe to Out-Null to prevent users from seeing the output in the console

## Guidance
If data would be displayed in the console, pipe to `Out-Null` to prevent users from seeing the output in the console. However, to simply suppress errors and continue executing, use `-ea 0`.

# What to use instead of `${Env:TEMP}`?
Use `${Env:USERPROFILE}\AppData\Local\Temp`. If Chocolatey's cache location is updated, the value `${Env:TEMP}` is remapped in `choco.exe` to Chocolatey's cache location. This can cause unwanted side-effects in your scripts.
