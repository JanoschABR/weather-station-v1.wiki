This page will describe how the data that is sent by the weather station is structured.

## Format
All the data sent from the weather station is XML.  
The data is sent to the server using HTTP POST requests.

Have a look at [Components, Circuit & Firmware](Components,-Circuit-&-Firmware#firmware) for info on how to change the server.  
You can find an example server in the [weather-station-example-server](https://github.com/JanoschABR/weather-station-example-server) repository.

## Structure
The XML data will contain a root tag named `data`.  
This tag contains a `scheme` and `version` parameter.  
The default `scheme` is `weather-station-v1`.
> If you change the way the XML is structured you should change the `scheme` and `version` accordingly.

Inside the `data` tag is a `report` tag. My idea behind the `report` tag was that you could have multiple reports of different types in the same `data` tag. As of right now the data sent by the weather station will only have one `report` tag.  

The `report` tag always contains an `identity` tag and may contain a `modules` or `status` tag.  

The `identity` tag has a parameter named `mac` which is the mac address of the device.  
This can be used to identify the device since all mac addresses are unique.

The `modules` tag contains a list of the modules this station has.  
A module is essentially just a source of data, such as a sensor.  
A module should always have an `id`, `type` and `value` parameter.

The weather station has two modules: `temperature` and `humidity`  
The temperature is specified in [Celsius](https://en.wikipedia.org/wiki/Celsius).

The `status` tag contains a `source` parameter, which as of right now will always be `startup`.
When implementing your own status report, this could be any reason a status report might be created, such as `user` or `loop`.

A `status` tag will contain multiple `value` tags, each with an `id` and `value`.  
This is usually debug information such as the reset reason of the ESP or how much RAM is currently in use.