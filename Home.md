Welcome to the Nucleo-G431KB_SetGetBaud wiki!

Note: Even though this was coded for a STM32G431, it should work for other STM32 families as well. I have not done a lot of regression testing. But I haven't run into any issues where the FW could not detect the unknown baud rate.


***

## This project will show you how to send a messages to the STM32 to change some variable values.
1. When sending a baud rate value, this will actually change the UART baud rate on the fly.
2. You can send a value to change a variable's value. You can also read back the variable's value.
3. If you send messages using the wrong baud rate, the FW will attempt to sync the baud rate.
  
### Changing UART baud rate on the fly
* You can change the baud rate by sending a message to the STM32 with an actual baud rate you want to use. Initially you need to be using the same baud rate.
* Once you change the baud rate, your sending device will need to use the same baud rate in order for the STM32 to receive the messages.
* If for some reason the baud rates don't match up, it'll still sync. See next section.

### Baud rate detection scheme
Some STM32, like the STM32F4, do not have auto baud rate detection. However, here is a little work around.
* If you don't know the initial baud rate of the STM32, you can still try and send a message. Once the correct baud rate is found, the message you send, will get a reply. The reply will show you the selected baud rate it was able to parse the message with.
* It may take 1-n amount of tries because the FW has to go through each baud rate in the lookup table until it syncs and you get a reply.

### How does the FW know the baud rate is out of sync?
* The HAL driver will call HAL_UART_ErrorCallback if it detects an error. It's usually a Framing Error, or a Noise Error. In this callback we try different baud rates from the lookup table and initialize the UART. Below is the lookup table of the different baud rate to look for.
```
uint32_t baudSelection[BAUD_SELECTION_SIZE] = {9600, 14400, 19200, 28800, 57600, 115200, 230400};
```
Now there can be different factors, mismatch baud rates, the amount of data bytes being sent, etc.., which could cause **HAL_UART_ErrorCallback** to be called 2-3 times instead of just 1 time. For each time the interrupt is called we increment the baud rate table lookup pointer. This could cause it to skip the intentional baud rate you're looking for. 

How do I know this? Because what should have taken 1-n (size of lookup table) amount of times, took longer to sync than expected. So put a counter in the HAL callback and saw the counter increment 2-3x for 1 message. It would skip the actual baud rate i needed. Eventually it chose the correct baud rate and finally synced.

To fix this issue, I've added a timer to wait 100ms before it increments the index pointer. This allowed the HAL driver some time to clear any pending error flags.

### How do we know if the STM32 and other Device's baud rate is in sync?
* You keep sending a message to get the baud rate until you get a valid reply. The valid reply will show you the baud rate it is currently using. 
* For example. The below output shows some communication from Docklight to STM32. The STM32 is set for 115200 by default. But Docklight is trying to send a message [TX] using 9600 baud rate. The first time Docklight does not get a reply, so the FW changes the baud rate starting with 9600 from the lookup table. Now that the baud rates match, I get reply on the second message [TX]. The reply [RX] shows the baud rate it is currently using.
```
10/5/2024 07:58:15.124 [TX] - get baud<CR><LF>

10/5/2024 07:58:15.713 [TX] - get baud<CR><LF>

10/5/2024 07:58:15.726 [RX] - Baud = 9600<CR><LF>
```