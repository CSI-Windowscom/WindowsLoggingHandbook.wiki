## Summary
Enabling this logging causes Windows Side by Side (SXS) bindings and probing to be logged.
## Description
This can be helpful diagnosing problems with Side by Side assemblies loading.  Many applications and much of the OS uses Side by Side to use specific DLL versions.
## Log Location
?
## Details
### Enablement
    #Process-SidebySideSXS-Enable.reg
### Removal
    #Process-SidebySideSXS-Disable.reg

## More Information Links