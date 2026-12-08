# pally appimage
this is just the full appimage folder structure of pally file paste. use this repository if you want to compile and package pally file paste as an appimage

# how to use
the `AppRun` file in the the root of this repo is actually a bash script. 
this bash script detects dotnet installation for your framework-dependent dotnet linux app.

replace the `AppRun` symlink file (if you have one) in the `AppDir/` folder with the bash script if you want a framework-dependent appimage.

if you want to create the appimage **with dotnet bundled**, replace the `AppRun` bash script with the symlink. to do that, delete the `AppRun` bash script in the AppDir folder and then run this command to create the symlink: `ln -s usr/bin/pallyFilePaste AppDir/AppRun`