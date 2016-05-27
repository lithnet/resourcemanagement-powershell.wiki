# Installing the PowerShell module
## Prerequsites
* If you are installing the module on a server other than a FIM Service server, then you will need to copy Microsoft.ResourceManagement.dll from the FIM Service server, and [register it in the GAC](https://msdn.microsoft.com/en-us/library/dkkx7f79(v=vs.110).aspx)
* PowerShell 3.0 or higher must be installed
* .NET 4.0 must be installed

## Installation process
* Download and run the [installer](https://github.com/lithnet/resourcemanagement-powershell/releases)

-or-
* Install from the [PowerShell Gallery](https://www.powershellgallery.com/) with PowerShellGet
```powershell
Install-Module LithnetRMA
```
## Loading the module
* Simply open a PowerShell console, and type

```powershell
Import-Module LithnetRMA
```
or
```powershell
ipmo LithnetRMA
```

