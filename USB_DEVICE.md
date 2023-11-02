# Abstract

This section is responsible for dealing with interaction and usage for the USB on the STM32...
Folders:
- [App](https://github.com/ugracing/UGR22_Data-Logger/wiki/USB_DEVICE#app)
- [Target](https://github.com/ugracing/UGR22_Data-Logger/wiki/USB_DEVICE#target)

## App:

### usb_device (.c/.h)

This seems to be a default file set up by the GUI, with the majority of the code being written by the IDE, the only user written code is inside the section:
```c
/* USER CODE BEGIN USB_DEVICE_Init_PostTreatment */
HAL_PWREx_EnableUSBVoltageDetector();
/* USER CODE END USB_DEVICE_Init_PostTreatment */
```

### usbd_desc (.c/.h)
This seems to be free of user code, and seems to be a standard code for defining the description of the USB device on plugging in, nothing interesting

### usbd_storage_if (.c/.h)
This seems to have some user code in:
```c
int8_t STORAGE_Init_FS(uint8_t lun)
{
  /* USER CODE BEGIN 2 */
  return (USBD_OK);
  /* USER CODE END 2 */
}
```
Which seems to just return a default USBD_OK if the Storage Init runs fine; In fact, this seems to be a thing that has been added for functions:
- STORAGE_Init_FS  (line 178-183)
- STORAGE_IsReady_FS (line 212-217)
- STORAGE_IsWriteProtected_FS (line 224-229)

Other user code includes:
- STORAGE_GetCapacity_FS (line 192 - 205):
   - This function fetches and provides details about the SD card's storage capacity by getting the number of logical blocks and the size of each block. 
   - The function is expected to return 0 upon a successful operation.
- STORAGE_Read_FS (Line 236-247):
   - This function is used to read data blocks from an SD card starting from a specified block address and for a specified number of blocks. The read data is stored into a provided buffer, and the function waits until the SD card is ready for another operation before returning a success status.
- STORAGE_Write_FS (Line 255-268):
   - This function writes data from a given buffer to an SD card, starting at a specified block address and for a specified number of blocks. After writing the data, the function waits until the SD card is ready for another operation before indicating success and returning.
- STORAGE_GetMaxLun_FS (Line 257-280):
   - This just seems to be a getter for (Storage LUN Number - 1):
   - Likely Meaning: "STORAGE Logical Unit Number".
   - LUN (Logical Unit Number) is commonly used in storage devices (like USB mass storage) to represent individual storage units. A value of 1 indicates there's likely one logical unit or partition on this storage device.

## Target:

### usbd_conf (.c/.h):

There's user code in the following:  
```c /* USER CODE BEGIN PFP */
/* Private function prototypes -----------------------------------------------*/
USBD_StatusTypeDef USBD_Get_USB_Status(HAL_StatusTypeDef hal_status);

/* USER CODE END PFP */
```
This just seems to be a private function prototype

```c
/* USER CODE BEGIN 2 */
  if (hpcd->Init.low_power_enable)
  {
    /* Set SLEEPDEEP bit and SleepOnExit of Cortex System Control Register. */
    SCB->SCR |= (uint32_t)((uint32_t)(SCB_SCR_SLEEPDEEP_Msk | SCB_SCR_SLEEPONEXIT_Msk));
  }
/* USER CODE END 2 */
```
When the low_power_enable option is set for the USB peripheral (hpcd), this code configures the microcontroller to enter a deeper sleep mode for power efficiency and to automatically return to this sleep mode after processing interrupts.

# END OF BLOCK
