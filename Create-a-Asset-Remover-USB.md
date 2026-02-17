## TL:DR
Im using WinPE to run the live Image, and Dell Command Center along with Lenovo Asset tag utility to achieve asset tag removal.

## Dell and Lenovo asset remover script

### Dell Asset Remover

1. Download the [Dell Command Center]()

### Lenovo Asset Remover

1. Download the WINAIA and WINAIA64 exe packages

## Windows PE Live USB Prep

1. Install [Windows ADK](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install) and the [WinPE addon](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe-intro?view=windows-11).

2. run the following command in Deployment and Imaging terminal, im using amd64 as it should be able to run on mostly any device.

   `copype amd64 C:\WinPE`

## Application and program loading

1. Mounting the WinPE image

   `Dism /Mount-Image /ImageFile:"C:\WinPE\media\sources\boot.wim" /Index:1 /MountDir:"C:\WinPE\mount"`

2. Adding additional packages for scripting and such

   `Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\WinPE-WMI.cab"`

   `Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\en-us\WinPE-WMI_en-us.cab"`

3. Adding the asset remover scripts and dependencies to mount

   Move neccessary files to "C:\WinPE\mount" folder, or at "C:\WinPE\mount\Windows\system32" depending on where you want to access the script from

4. Explorer++

    I like to use explorer as an additional UI to better navigate when in the PE environment

5. Saving changes to the boot.wim file

   `Dism /Unmount-Image /MountDir:"C:\WinPE\mount" /Commit`

## Adding Script to autorun on boot

    This can be achieved by adding it to inside 

    `/Windows/System32/startnet.cmd`

## Burning USB

1. replace D: with what drive your USB is located on.

   `MakeWinPEMedia /UFD C:\WinPE D:`

2. for an ISO version use this command instead

   `MakeWinPEMedia /ISO C:\WinPE C:\WinPE.iso`