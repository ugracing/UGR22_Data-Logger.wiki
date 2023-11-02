# Abstract

This section is responsible for dealing with the FAT file system for the USB and SD card
Folders:
- [App](https://github.com/ugracing/UGR22_Data-Logger/wiki/FATFS#app)
- [Target](https://github.com/ugracing/UGR22_Data-Logger/wiki/FATFS#target)

## App:
### fatfs (.c/.h):
The only section of code that has been edited has been the addition of `return 0;` inside the function get_fattime()

## Target:
### bsp_driver_sd (.c/.h):
Unedited

### fatfs_platform (.c/.h):
Unedited

### sd_diskio (.c/.h):
Unedited

### ffconf (.h):
This seems to be a standard config file; I wont bother documenting, comments galore.