# Datalogger Wiki Home
Welcome to the UGR22_Data-Logger wiki!

This is going to be a longer project, but the core idea is to document what all sections of code are doing, and potentially discuss what could be done better

# Repo Structure:
This is going to be a text representation of what's happening:

## Top Level:

So first we have our project files:
- .cproject
- .mxproject
- .project

We also have config files such as:
- "Data-Logger Debug.launch": Possibly a configuration file for launching debugging sessions. It has default known CAN packets.
- "Data-Logger.ioc": This file contains settings for the STM32...
- "STM32H743VITX_FLASH.ld" & "STM32H743VITX_RAM.ld": These appear to be linker script files related to the STM32H743VITX microcontroller, focusing on its FLASH and RAM configurations. 

Beyond this we have the folders:
- [Core](https://github.com/ugracing/UGR22_Data-Logger/wiki/Core)
- [Debug (ARCHIVE)](https://github.com/ugracing/UGR22_Data-Logger/wiki/Debug)
- [FATFS (ALMOST NO USER CODE)](https://github.com/ugracing/UGR22_Data-Logger/wiki/FATFS)
- [USB_DEVICE](https://github.com/ugracing/UGR22_Data-Logger/wiki/USB_DEVICE)
- [Drivers (NO USER CODE)](https://github.com/ugracing/UGR22_Data-Logger/wiki/Drivers)
- [.settings (NO USER CODE)](https://github.com/ugracing/UGR22_Data-Logger/wiki/settings)
- [Middleware (NO USER CODE)](https://github.com/ugracing/UGR22_Data-Logger/wiki/Middleware)
- [UGR-22-Schem etc. (NO USER CODE)](https://github.com/ugracing/UGR22_Data-Logger/wiki/Schematic-Gerbers)

