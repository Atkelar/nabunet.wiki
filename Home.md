# Welcome to the "nabunet" wiki!

First and foremost, the name "nabunet" is a working title and "slugline" for this project; If I (or someone else) mange to come up with a better one... I'll gladly change it, just avoid suggesting any "McBoatface" style suggestions please :)

I'll be using the wiki to jot down some progress and documentation as I go along, mostly to keep a diary of sorts.

# Documentation

* The modem parts
  * [Hardware](modem_hardware)
  * [Operation overview](modem_overview)
  * [Modem Protocol](modem_protocol)

# Chronology

* In November 2022, Adrian showcased the Nabu on his YouTube channel and I ordered one the same day (probably even hour) that the video went live.
* Some time in December 2022, it arrived, just when I had no time to tinker with it for some time
* Late March 2023 saw me unboxing it and getting the hardware components ready.
* Early April was the "putting it together again" part, as well as the first casual steps in the reverse engineering
* Mid to late April I managed to get my own code assembled and uloaded via an improvised "hard coded" modem substitute on an Arduino Mega
* This is when I released my first video on the subject https://www.youtube.com/watch?v=UdMwGuGH9Og
* Late April to early May I managed to cobble together a  [breadboard prototype](breadboard_modem_prototype) for the modem design
* Mid May and the prototype (version 1.5) PCB arrived. Populated it and the programmer board, successully initialized firmware!
* End of May: First steps in proper code are made: keyboard and some screen code works in proposed "Kernel", config program load and update works in Firmware.
* Early June: Got the modem protocol sorted out in a first version; It works for the configuration calls.
* Mid July: The modem code got a major revision: separated out files and reworked some firmware code into C++ classes and most of all: the server is now running in a basic version, including the capability of hosting a boot image!

# Notes

  * [VDP](VDP_Notes)