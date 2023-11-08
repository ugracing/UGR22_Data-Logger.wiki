## Abstract:

TODO:
- Make Navigation easier here, this is a mess
- Finish it..
- potentially compartmentalise main into another readme?

### Inc / Src

##### CANFD (.c/.h)

This seems to be a class designed for interacting with the CAN / Flexible Data-rate CAN (FDCAN) bus using a filter, that is potentially majority user written, it includes:
- FDCAN_Config :
   This is just generic (seemingly) code for configuration of a CAN input (Rx) port, is also includes some commented out debug code for testing whether our CAN bus Filter has been configured or not.
- numPlaces:
   ❓ This is an interesting implementation to find the number of places in the 64bit number passed in

- CANFD_Data_Process: 
   First we search the CANFD frame ID in our config array, and if we find it, found get set to 1 and we break, otherwise we format the data from the 
   CANFDFrame into Hex, immediately appending them onto WriteArray after the position specified by StrIndex.
   If we found the ID earlier in config, we then do the following:
   - inst gets filled with the corresponding config data
   - strtok splits the instruction into an array and then a loop processes each item
   - digits is then set to the number of digits in .distribution of our correct config, using our funny user-defined function
   - For each item/token "ptr" the size is just determined based on some math on the .Distribution of the config
   - depending on the size of this, we "dynamically" using a switch choose how many bits of data per token we want to use for storage using bytes/shorts/ints/longs
   - strIndex is incremented accordingly, and gets returned

- CAN_Data_Process:
  Confusingly Enough this seems to do the same as CANFD_Data_Process earlier, just for the slightly different CANFrame (rather than CANFDFrame)

- HAL_FDCAN_RxFifo0Callback:
  This seems to be a callback function that gets called everytime theres a new message on the CAN RxFifo 0, the naming suggests its supposed to be used with the controllers Hardware Abstraction Layer (HAL) library for FDCAN. More specifically this coed seems to handle incoming messages, and toggle an LED to indicate a received message, and then process the messages data based on its format and type. 
  More specifically it:
    - Checks if we're transmitting on RxFifo 0,
    - Checks if it is "classic CAN" or FDCAN, and based on that sets the data of CanFrame, as well as memory copying the relevant data in from the Rx Data

##### GPS (.c/.h)
This is a general file that handles GPS Usage, this will potentially require modification in the future:
[A fun resource](https://gpsd.gitlab.io/gpsd/NMEA.html)

- gps_msg_config:
   - This checks the length of the nema (I'm assuming this is meant to be NMEA command?) to be 3, which is standard for this data, and returns 1 if its not of the specified status, which is an error return
   - It does a relatively standard checksum of the NMEA message with XORing each character
   - The checksum is then formatted into a string in the form of "*c" with c being the checksum in hex
   - It formats a string that starts with a "$" and then the message that follows, followed by the checksum and then a '\r\n'
   - Finally it formats and prints the message, and checks the message is sent

- gps_rate_config:
   - It first defines how long the message should be, with 6 bytes for the main payload
   - It then initialises an array 'msg' of length 14 (bytes)
   - This took a lot of googling but these first two bytes `0xB5` and `0x62` are standard sync characters for the UBX protocol [Extra on this^](https://github.com/commschamp/cc.ublox.commsdsl)
   - msg[2] and msg[3] denote the message class (read on the link) and ID, this seems to specify a configuration message for rates based on the class
   - msg[4] and msg[5] specify the length, interestingly as the payload we mentioned earlier is less than 256, we only store the 6 in msg[4] and msg[5] is just 0, this also indicates its little endian.
   - msg[6] and msg[7] are for specifying the measuring rate (ms), again, read the note on msg[4/5] for how this is stored.
   - msg[8] and msg[9] are for specifying the navigation rate(cycles), read above
   - msg[10] and msg[11] are for specifying the time reference (UTC or GPS time)
   - msg[12] and msg[13] are for storing the checksum of the data from 2-11, which we calculate in the lines before
   - finally we transmit the message over UART and check its transmitted correctly and then return 0 from the function. 

- get_date_time:
   This was hell to research, and is genuinely why I wanted to make the wiki in the first place, but turns out sending the command PUBX,04 to the GPS we request it to return it's date and time information, and the rest of this function is just creating a check sum, and formatting it, and sending the UART message and returning the data received. ~~what a headache~~

The rest of this file is just generic functions to prevent things from breaking... don't touch.

##### MY_NRF24 (.c/.h)
This is not our code for the radio transmitter, taken from some youtuber, and it well documented, no work for me to do here

##### buffer (.c/.h)
- ~~TODO~~

##### main (.c/.h)
- ~~TODO~~
- ~~oh god~~

##### myprintf (.c/h)
- ~~TODO~~

##### stm32h7xx_hal_msp (.c/.h)
- ~~Probably not TODO~~

##### stm32h7xx_it (.c/.h)
- ~~Probably not TODO~~

##### syscalls (.c/.h)
- ~~TODO~~

##### sysmem (.c/.h)
- ~~TODO~~

##### system_stm32h7xx (.c/.h)
- ~~Probably not TODO~~

##### nRF24L01 (.h)
-  ~~Probably not TODO~~

### Startup
This includes only one file:

##### startup_stm32h743xx (.s)
This just defines the vector table for the microcontroller 
For the curious: [Interrupt Vector Table](https://en.wikipedia.org/wiki/Interrupt_vector_table)
Of no use to us


### Added Notes:

I thought this would be a good section for added notes, and general code I would like changed/fixed


#### Notes:
##### Core/Src/CANFD (general)
We seem to switch from the generic config code being written as FDCAN_Config, but the rest of the code seems to be in the form CANFD, until HD_FDCAN_RxFifo0Callback, just an odd inconsistency, which at this point there isn't much point fixing given how much else it might break, but is to be noted.
##### Core/Src/CANFD.c (lines 278-283)
There is commented out code here that prints out the actual data thats being read in, that can be really useful if something breaks to check if we're actually receiving data at all.


#### Code to fix:

##### Core/Src/CANFD.c (Line 65-82):
```c
int numPlaces (uint64_t n) {
	if (n < 10) return 1;
	if (n < 100) return 2;
	if (n < 1000) return 3;
	if (n < 10000) return 4;
	if (n < 100000) return 5;
	if (n < 1000000) return 6;
	if (n < 10000000) return 7;
	if (n < 100000000) return 8;
	if (n < 1000000000) return 9;
	if (n < 10000000000) return 10;
	if (n < 100000000000) return 11;
	if (n < 1000000000000) return 12;
	if (n < 10000000000000) return 13;
	if (n < 100000000000000) return 14;
	if (n < 1000000000000000) return 15;
	return 16;
}
```
Overall this is just a hilarious solution, you got to give point for effort I suppose, but there are so many better ways to do this I dont know where to start

