## Requirements 
* Windows 10
* Java
* QZ Tray (version. 2x)

## Installation steps 
1. Download and install the latest version of QZ Tray. You can download it [here](https://qz.io/download/). You will be prompted to install Java during the install of QZ Tray if it is not on the computer.

2. After the instalment of QZ Tray - start it and right click the Icon in the system tray. Please check "Automatically start" 

3. Install JuniperPOS application from the appx-file. You must enable Windows 10 to sideload apps first. A guide can be found [here](https://www.windowscentral.com/how-enable-windows-10-sideload-apps-outside-store)

4. To enable the Windows 10 App to communicate through localhost on the computer the following steps are required:
* Run Powershell as Administrator  
* Command: `Get-AppxPackage *JUNIPER*`  
* PackageFamilyName will appear in the list, copy this for next step.
* Run CMD as administrator, and type command: `checknetisolation loopbackexempt -a -n=<PackageFamilyName>`  

