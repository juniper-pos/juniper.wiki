1. Download and install the latest version of QZ Tray. You can download it [here](https://qz.io/download/). You will be prompted to install Java during the install of QZ Tray if it is not on the computer.
2. After the instalment of QZ Tray - start it and right click the Icon in the system tray. Please check "Automatically start" 

2. Install JuniperPOS application from the appx-file. To enable the Windows 10 App to communicate trough localhost on the computer the following steps are required:

3. Run Powershell as Administrator  
4. Command: `Get-AppxPackage *JUNIPER*`  
5. PackageFamilyName will appear in the list, copy this for next step.
6. Run CMD as administrator, and type command: `checknetisolation loopbackexempt -a -n=<PackageFamilyName>`  

