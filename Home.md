![](https://github.com/tass-belgium/picotcp/blob/master/docs/wiki_images/picoTCP_logo.png)

picoTCP is the answer for a size, speed and feature conscious open source TCP/IP stack for embedded devices. It is actively being developed by Intelligent Systems / Altran, and specialists in embedded software. To get a general overview, please have a look at our website: http://www.picotcp.com/about/

# Getting Started
Do you have 15 minutes to spare, then this is your place to start with picoTCP. Once you went through our [[getting started guide|Setting-up-the-environment]] (on the right) you will be a picoTCP expert in no time. Try out the examples, get started on your own platform and connect your device to the internet!

# picoTCP on the internet

* User Manual: http://docs.picotcp.com/user_doc.pdf
* E-Mail: info@picotcp.com  
* Website: http://www.picotcp.com  
* Jenkins: http://jenkins.picotcp.com:8080
* TICS: http://tics.picotcp.com:42506/TIOBEPortal/TICS
* GitHub: https://github.com/tass-belgium/picotcp  
* Latest stable release: https://github.com/tass-belgium/picotcp/releases    
* Twitter: https://twitter.com/picoTCP   
* Facebook: https://www.facebook.com/picoTCP  

# picoTCP works with ...
## Platforms
* ARM Cortex-M series
    * ST Micro STM
    * NXP LPC
    * TI Stellaris
    * Freescale K64F
* ARM ARM9-series
    * ST Micro STR9
* Texas Instruments
    * MSP430
* Microchip
    * PIC24
* Atmel
    * AVR 8bit
* Linux
    * User space (TUN/TAP)
    * Kernel space
* Windows
    * User space (TAP)

## Network drivers
* BCM43362 (IEEE 802.11)
* MRF24WG (IEEE 802.11)
* LPC Ethernet ENET/EMAC (IEEE 802.3)
* Stellaris Ethernet (IEEE 802.3)
* STM32 Ethernet (IEEE 802.3)
* Wiznet W5100 (IEEE 802.3)
* USB CDC-ECM (CDC1.2)
* PPP
* Virtual drivers
    * TUN/TAP
    * VDE
    * Libpcap

## (RT)OSes
* No OS / Bare metal
* FreeRTOS
* mbed-RTOS
* Frosted
* linux / POSIX
* MS DOS
* MS Windows

## Libraries
* wolfSSL
* mbedTLS
* Mongoose RESTful library
* MicroPython
* HTTP library
* ZeroMQ (WIP)
* MQTT

## Compilers
* GCC
* Clang
* TCC
* ARM-RCVT
* IAR
* XC-16
* MSP-GCC
* AVR-GCC