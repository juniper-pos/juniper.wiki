1. Innstall JuniperPOS application
2. Run Powershell as Administrator  
3. Command: `Get-AppxPackage *JUNIPER*`  
4. PackageFamilyName will appear in the list, copy this for next step.
5. Run CMD as administrator, and type command: `checknetisolation loopbackexempt -a -n=<PackageFamilyName>`  

