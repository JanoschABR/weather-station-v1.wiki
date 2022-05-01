This page will describe how to build your own weather station using my design.

## Components
 - ESP8266 based Microcontroller, such as the NodeMCU
 - DHT based temperature and humidity sensor, such as the DHT21
 - An LED (Must be 3.3v tolerant)
 - 5v power supply
> Note: If you do not use a DHT21, you need to change it to the correct type [in the code](https://github.com/JanoschABR/weather-station-v1/blob/0c184d59b0bb801ab3f2f3a30e58a5236c3d7a91/firmware.ino#L60).

## Circuit
![Circuit Diagram](https://github.com/JanoschABR/weather-station-v1/blob/91200575b438c1c7c5c914d66fdd9ffe91852669/assets/circuit.png)

## Firmware
> Make sure you select the `Generic ESP8266 Module` board configuration.

Before uploading the firmware, you need to make sure the data is actually sent to your server.
This server can be in your local network, though then you need to make sure the IP Address doesn't change.

To change it, simply replace the value of [`server`](https://github.com/JanoschABR/weather-station-v1/blob/0c184d59b0bb801ab3f2f3a30e58a5236c3d7a91/firmware.ino#L55):
```cpp
const char* server = "999.999.999.999";
```

> Assuming the `server` is `example.org`, the data will be sent to `http://example.org:16415/put`  
> You can change this in the [`send_to_server`](https://github.com/JanoschABR/weather-station-v1/blob/0c184d59b0bb801ab3f2f3a30e58a5236c3d7a91/firmware.ino#L300) method if you need to.