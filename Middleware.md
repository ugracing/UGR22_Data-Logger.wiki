## Abstract:
This has no user code inside it, however provides useful and important functionality, if we are having issues with USB devices, this could be a really useful place to find out how these things are driven

### ST/STM32_USB_Device_Library
#### Class/MSC
This is generally a folder that deals with the specifics of USB Mass Storage Class:
##### usbd_msc (.c/.h)
This is the core driver class for specificity of Mass Storage Class applications of USB devices.
##### usbd_msc_bot (.c/.h)
This code is designed particularly for Mass Storage Class (MSC) Bulk-Only Transport (BOT) 
##### usbd_msc_data (.c/.h)
This is seemingly just code that generates inquiry data about the boards USB MSC device? unsure
##### usbd_msc_scsi (.c/.h)
SCSI is an older standard for data transfer between computers and peripheral devices like hard drives, but it's still used, particularly in embedded systems or in virtualized environments where SCSI commands are emulated over USB or other interfaces.

#### Core
This is general "driver" code for USB devices
##### usbd_core (.c/.h)
This seems to be some general USB "device" set up code, with no user code included, standard STM32 stuff 

##### usbd_ctlreq (.c/.h)
Again there doesnt seem to be much in the way of actual user code, however this code is general STM32 stuff for interfacing with the USB "device"

##### usbd_ioreq (.c/.h)
Suggested by the name this code is built for handling data being sent over USB channels, including generally receiving data, sending zero length packets which is noted as "CtlSendStatus", which is followed with code that does the same in reverse. The only potentially useful function from here is the one that returns the received data length

###### usbd_def (.h)
Just a lot of definitions for USB relevant functions, could potentially be useful as a general look up table for some parameters though

### Third_Party/FatFs/src
This seems to be code to deal with the FAT filesystem that is used
###### ff (.c/.h) 
This seems to be a generic FAT File config thing, including a wild assortment of different languages including but not limited to, french-canadian, KBL (??), Baltic (whatever that is) and others

###### diskio (.c/.h)
Low level disk I/O module skeleton for FatFs

###### ff_gen_drv (.c/.h)
Again, as suggested within the name this is a generic driver for the FAT File System