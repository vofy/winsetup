# WinSetup script

Available package collections:
- `classic` - Customers and family collection
- `workstation` - My collection
- `gaming` - Gaming collection
- `nvidia` - Nvidia GPU collection
- `intel` - Intel Driver Manager (AGPU, WiFi, Ethernet)

## Download and run script
```powershell
winget install Git.Git Microsoft.PowerShell
git clone https://git.vofy.cz/vofy/winsetup.git
.\winsetup\setup.ps1 -collections classic,workstation,gaming,nvidia,intel
```
