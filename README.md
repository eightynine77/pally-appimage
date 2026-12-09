# pally appimage
this is just the full appimage folder structure of pally file paste. use this repository if you want to compile and package pally file paste as an appimage

# how to use
the [AppRun](https://github.com/eightynine77/pally-appimage/blob/main/AppRun) file in the the root of this repo is actually a bash script. 
this bash script detects dotnet installation for your framework-dependent dotnet linux app.

replace the `AppRun` symlink file (create one if you haven't yet) in the [AppDir/](https://github.com/eightynine77/pally-appimage/tree/main/AppDir)folder with the bash script if you want a framework-dependent appimage.

if you want to create the appimage **with dotnet bundled**, replace the [AppRun](https://github.com/eightynine77/pally-appimage/blob/main/AppRun) bash script with the symlink. to do that, delete the [AppRun](https://github.com/eightynine77/pally-appimage/blob/main/AppRun) bash script in the [AppDir/](https://github.com/eightynine77/pally-appimage/tree/main/AppDir) folder and then run this command to create the symlink: `ln -s usr/bin/pallyFilePaste AppDir/AppRun`

# PLEASE READ
there are symlink files in this repo. obviously, you can't just download this repo normally on github web (github.com) and expect them to work (github will turn those symlinks into text or other type of files). you have to use `git` to preserve those symlink files