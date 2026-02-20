# List of ISO's to burn

1. ESR (the recovery target disk image)  - 13GB (needs physical 15 GB)
2. Sonoma - 13.7 GB (needs physical 15.5 GB)
3. Sequio - 15.71 GB (needs physical 17.5 GB)
4. Ventura - 12.24 GB (needs physical 15 GB) 

Total required space = 15G + 16G + 18G + 15G = 64G

## Steps to create
1. **Prep the USB with partition tables for each image**

    `diskutil list`

2. **Create the partition table for the drive** ( each image with 15GB 4 x 15G = 60GB )

    `sudo diskutil partitionDisk /dev/<disk label> GPT JHFS+ "Ventura" 15G JHFS+ "Sonoma" 16G JHFS+ "Sequoia" 18G JHFS+ "ESR" 15G `

3. **Make sure the installers are in application folder on your Mac**

    `/Applications/<your install files should be here>`

4. **Create install media on each partition for the Mac OS**

    `sudo /Applications/Install\ macOS\ Ventura.app/Contents/Resources/createinstallmedia --volume /Volumes/Ventura --nointeraction`

    `sudo /Applications/Install\ macOS\ Sonoma.app/Contents/Resources/createinstallmedia --volume /Volumes/Sonoma --nointeraction`

    `sudo /Applications/Install\ macOS\ Sequoia.app/Contents/Resources/createinstallmedia --volume /Volumes/Sequoia --nointeraction`

5. **Copy the recovery image .dmg file to the newly created ESR Drive**

    easiest way is copy pasting the file to the directory directly

6. **Eject the drive**


***


![Thats It](https://media1.tenor.com/m/gUc8oy81HkgAAAAC/thats-all-folks-ending.gif)

Enjoy using the drive to recover devices
