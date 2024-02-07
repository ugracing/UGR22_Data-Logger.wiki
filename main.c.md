This file is big enough to warrant its own page.


## main()
#### Non User Init
This function starts off, resetting HAL, and therefore all peripherals
the comment is:
`/* Reset of all peripherals, Initializes the Flash interface and the Systick. */`

It then configures the system clock using:
`SystemClock_Config();`

It then does a standard init of all peripherals
#### User Init

###### GPIO
It toggles the GPIO_PIN_0 with  `HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_0);`

![image|300](https://github.com/ugracing/UGR22_Data-Logger/assets/142335830/9bd95204-67ad-47de-8fff-2c128b864712)

###### Telemetry
This seems to be bugged or weird, but the general logic is:
`NRF24_begin({GPIO PIN}, {CS PIN}, {CE PIN}, {SPI handler})` which inits the 
then there is a UART debugging section thats commented out.

There seems to be an indented block that seems to handle no transmission acknowledgement which runs the following.
- Stop listening to the NRF
- Open a TX writing pipe, which can't be done while listening.
- Set auto acknowledgement off
- Set the RF channel to 42 (this is different to the Init, and is a u8 int that gets written to REG_RF_CH) and set Payload Size to 32 (already set in the begin)


###### FDCAN
PRINTF("Starting")
`FDCAN_Config(&hfdcan1);` # POTENTIAL ISSUE &hfdcan1 is an instance of FDCAN_HandleTypeDef which doesn't seem to be recognized. Import error?

###### GPS
`HAL_UART_Receive_DMA(&huart3, (uint8_t *)rxBuf, BUFFLENGTH);`
We set up a function that sets the HAL to receive DMA UART data over the address of huart3, adding the data to rxBuf, with the BUFFLENGTH being the size of the UART buffer.

A line that sleeps the HAL for a whole second follows, presumably to allow the GPS to send meaningful data (maybe an ack?).

the GPS rate is then set.

Then we call gps msg config for every message type/protocol under the sun

Then we mount the filesystem of the machine with:
`if(f_mount(&myFATAFS, SDPath, 1) == FR_OK){`
And check if we have a config.csv with:
```c
 char ConfigPath[] ="Config.csv\0";
 char ConfigParams[20000] = {0};
 //Tries to open config File
 if(f_open(&Config, ConfigPath, FA_READ) == FR_NO_FILE){
```
If this doesnt exist it creates the config file with the following  
      
CONFIG FILE:
- TODO

Otherwise it reads in the data from the file.

It then closes the config file and presumably prints the config parameters




 
