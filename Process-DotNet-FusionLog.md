## Summary
Enabling this logging causes the .NET bindings to be logged.
## Description
This can be helpful diagnosing problems with .NET assemblies loading when:
* An assembly cannot be found
* The wrong assembly version loads
* The assembly is loading from an unexpected path

## Log Location
The log location is specified in the log enablement settings.
## Details
### Enablement
    #Process-DotNet-FusionLog-Enable.reg
    [HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Fusion]
    "ForceLog"=dword:00000001
    "LogFailures"=dword:00000001
    "LogResourceBinds"=dword:00000001
    "LogPath"="c:\\users\\public"
### Removal
    #Process-DotNet-FusionLog-Disable.reg
    [HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Fusion]
    "ForceLog"=-
    "LogFailures"=-
    "LogResourceBinds"=-
    "LogPath"=-

## More Information Links