This page will describe how to configure the weather station after you've built it.

## Serial Connection
The station is set to use a baud rate of `74880`.
After connecting to it using Serial you will be able to see a log of messages telling you what's going on.  

If any errors occur the status LED will blink ***slowly***.  
![Status LED when an error occurs](https://github.com/JanoschABR/weather-station-v1/blob/f16e1d81e4a19643ec5f4c584a331f3971822cc4/assets/error.gif)

## Entering configuration mode
During startup the status LED will blink. While it is blinking, you can press the FLASH button to enter configuration mode.

![Status LED during startup](https://github.com/JanoschABR/weather-station-v1/blob/91200575b438c1c7c5c914d66fdd9ffe91852669/assets/startup.gif)

## Configuration options
When you have entered configuration mode, a small "menu" will show you all configuration options:

    Configuration options:
	    (1): Change WiFi SSID
	    (2): Change WiFi Password
	    (3): View device info
	    
	    (4): Restart
	    (5): Save and Restart
	    (6): Continue
	    
 - "Change WiFi SSID" will allow you to change the SSID (aka. Name) used by the WiFi module.
 - "Change WiFi Password" will allow you to change the password used by the WiFi module.
 - "View device info" will show you some basic info about this device, such as it's mac address.
 - "Restart" will restart (aka. reset) the chip. Any changes made will be lost.
 - "Save and Restart" will save any changes and restart (aka. reset) the chip.
 - "Continue" will exit the configuration mode. Any changes made will be lost.