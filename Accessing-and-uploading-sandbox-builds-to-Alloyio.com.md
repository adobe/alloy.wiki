Access to Sandbox VM.

1. Access to Azure is required. Make sure you're added as a user to DMa/AEP Alloy PRD (AZR3315).
1. Connect to Cisco VPN and SSH out on corp.
1. Check if your VPN/SSH session IP is added to the whitelist. 
1. a) Navigate to "@adobe.onmicrosoft.com/resource/subscriptions/*SUBSCRIPTION ID*/resourceGroups/Alloy/providers/Microsoft.Compute/virtualMachines/alloyioVM/networking"
1. b) Under the "Port_22" property, add IP to "Source IP addresses/CIDR ranges". 
1. c) Save and wait 30 seconds.
1. Use SFTP client to connect to host using your credentials. The host IP is listed under "alloyVM".

Building and Uploading the Alloy sandbox.

1. Pull the latest version of Alloy on Main.
1. Cd Into the sandbox directory and install the dependencies.
1. Cd back to root and run "sandbox:build" to build the Alloyio.com sandbox.
1. To upload the latest to Alloyio.com
* 1. a) SFTP into "alloyVM"
* 1. b) Navigate to "/var/www/alloyio.com/sandbox/build"
* 1. c) Upload the sandbox build output from "sandbox/build" into the VM build directory.

