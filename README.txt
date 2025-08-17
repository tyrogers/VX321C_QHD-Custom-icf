As I am unable to upload the requisite .icm due to copyright law, and the .icm is otherwise inaccessible to those who may want to use it in Windows 11, I'm going to walk you through the process to get it yourself here. The .icf file uploaded is of my own creation.

To get the .icm file for manufacturer coloration, go to https://www.viewsonic.com/global/support/downloads, enter product name "VX3218C-2K" and download "Standard Monitor Driver Unsigned Windows x64", then unpack the zip and unpack "Standard_Monitor_Driver_Unsigned_x64.exe" (which is a glorified archive file apparently). Inside of the rendered folder, enter Disk1, copy data1.cab and data1.hdr, put them in an editable file close to root. (I chose C:\temp\filename). Open powershell and use i6comp to bypass the InstallShield wrapping, here's the commands you'll want.

New-Item -ItemType Directory -Force -Path C:\Temp\filename | Out-Null
& 'C:\Tools\i6comp.exe' e 'C:\Temp\IS6WORK\data1.cab' 'VX3218C_QHD.icm' 'C:\Temp\filename'

This will dump the ICM from the source file for usage. Make sure to move the ICM into the same folder as the custom .icf before attempting installation.

To install the driver, use device manager and navigate to your generic display driver, right click -> update driver -> browse my computer for drivers -> Let me pick from a list of available drivers on my computer -> navigate to .icf file location.

You'll need to disable driver signature enforcement, which is easy to look up.

Also - This is an unsafe thing for you to do. By downloading this custom .icf and disabling driver signature enforcement, you're trusting me - a total stranger - to be acting with good intentions. You probably shouldn't download this file and go through the steps I descibed, just on principle. 

Refer to my LICENSE file if you screw up your PC and you're mad about it.