# The modem prototype...

I started off with the main components I had around and was already somewhat familiar. The core should be something that can connect to the WiFi network witout too much additional componets and still can drive the UART lines directly. My sight fell on a bunch of ESP8266 12E chips that I got for a small "IoT" lecture I did some years ago. They might be sub-standard by today's standards, but I still think they will do fine for this project, and... they are here; five of them, so I can relax in case one has an unfortunate accident.

I needed to get my code up and running on the bare metal chip version though; I didn't want to retro-fix anything later that wouldn't work when there is no support electronics around anymore. So... a bit of botching later, I had it on a piece of perfboard and could connect it to the breadboard components.

Since the ESP is 3.3V and I need 5V for the transmission lines, a logic shifter was required. 

At first I also wanted to add a dedicated EEPROM, but that idea didn't work out at all due to limitations in the number of pins on the ESP.

But a big thing for me was the integration of an SD card that could hold local, removable storage for the modem. That took ages to get right in "bare metal" world. Sheesh, the documentation on the interwebs is sketchy at best.

Now, after a few days of some hard core coding and debugging, I finally got a prototype working that can boot the configuration program into the NABU directly from the internal EEPROM of the ESP chip, can boot into a servicing mode (by pressing the only button during boot) and also load an updated configuration program image from an SD card in that servicing mode. The good thing here is that this mode doesn't need a channel code, so it's pretty much a direct boot-into-app thing.

Next steps: Check and compare the working circuit with my schematic in KiCad, update the PCB to match, order a minimum quantity...

While the PCBs are on the way, I can now continue to write my "Kernel", mostly to include it in the modem config program as a primary test case and then make sure that I can set the network paramters and settings via that app... But since I can do that via a simple SD card now, it's less of a nightmare with cables strung up all over!

![photo_2023-05-05_01-42-48](https://user-images.githubusercontent.com/24630074/236520578-e60da12b-ff05-4611-855f-14959b225196.jpg)

![photo_2023-05-05_01-42-54](https://user-images.githubusercontent.com/24630074/236520517-7229e108-f817-4fce-974c-e773977e81bf.jpg)

## First PCB edition (version 1.5)

With the PCB version of the hardware - despite having some teething issues - it's going to be much more comfortable to write/test software. Not having to pick individual wires out of the breadboard will help a bunch!

![photo_2023-05-13_02-36-22](https://github.com/Atkelar/nabunet/assets/24630074/ec07ab04-fdb2-482c-b10f-924ecbe28599)

## First Impressions of the configuration program
![WiFiSample](https://github.com/Atkelar/nabunet/assets/24630074/deb187bb-4d42-4d38-bf71-c9c91e2418a8)
