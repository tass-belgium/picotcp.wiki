# Prerequisite packages

Please make sure you have the latest version of the following packages installed on your OS:
* vde2 
* libvdeplug (development files)
* libpcap (development files)

e.g. for Ubuntu 14.04:
```
$ sudo apt-get install vde2
$ sudo apt-get install libvdeplug2-dev   
$ sudo apt-get install libpcap0.8-dev   
$ sudo apt-get install openvpn
```
e.g. for OpenSUSE and derivatives
```
$ sudo zypper install vde2
$ sudo zypper install libvdeplug3-devel
$ sudo zypper install libpcap-devel
```
e.g. for Arch Linux
```
$ sudo pacman -S vde2
```
# Virtual devices
Sometimes you just want to mess around with some code without having hardware near at hand. picoTCP has **tun/tap** and **vde** support so it can run natively on your Linux distribution of choice without a problem! 
For more info we refer to:
https://www.kernel.org/doc/Documentation/networking/tuntap.txt    
http://sourceforge.net/p/vde/wiki/Home/

# Example application (outdated)
Note: You can find all code at https://github.com/TASSDevon/pico_examples/   

It’s time to build a simple application from the ground up. As we’re still working in Linux, we need to compile picoTCP for a POSIX environment. In the picoTCP folder run:
```
$make posix
$make
```
Now copy the **libpicotcp.a** file and the header files from the **build/** folder to your own application’s folder so we’ll be able to call functions from the library. Header files go into **include/** and our picoTCP library file goes into the **lib/** folder.

Let’s make our lives a little easier by using a Makefile so we can just call $make.
```
CC=gcc
CFLAGS=-Iinclude/ -L./lib/ -lpicotcp

.PHONY: clean
 
all: picoTest
picoTest: main.o
        $(CC) -o picoTest $^ $(CFLAGS)
 
clean:
        rm -f picoTest *.o
```

From here we create the very basics of our application. If you compile and run the following code you’ll be able to ping your very own picoTCP powered application!
````
#include <stdio.h>
 
#include "pico_stack.h"
#include "pico_config.h"
#include "pico_ipv4.h"
#include "pico_icmp4.h"
#include "pico_device.h"
#include "pico_dev_tun.h"
 
static struct pico_device *pico_dev;
 
int main(int argc, char** argv)
{
        struct pico_ip4 my_ip;
        struct pico_ip4 netmask;
 
        pico_string_to_ipv4("192.168.5.10", &my_ip.addr);
        pico_string_to_ipv4("255.255.255.0", &netmask.addr);
 
        printf("picoTest start!\n");
        pico_stack_init();
 
        pico_dev = (struct pico_device *) pico_tun_create("tun0"); 
        if(!pico_dev) {
                printf("Error creating pico device, exiting...\n");
                exit(1);
        }
 
        pico_ipv4_link_add(pico_dev, my_ip, netmask);
 
        printf("Starting picoTCP loop\n");
        while(1) {
                pico_stack_tick();
                PICO_IDLE();
        }
}
```

The code is pretty straightforward. First the IP and netmask we’re going to use is converted into an IP format. Continued by initialising the stack and creating the TUN device. If that is successful we assign the IP and netmask. Finally we start the main loop.

At this point you can ping your application as follows:
```
$make
$sudo ./picoTest
```
And type the following in a second terminal:
```
$sudo openvpn -mktun --dev tun0
$sudo ifconfig tun0 192.168.5.1/24
$ping 192.168.5.10
```
Congratulations, you just pinged your very own application and got a reply with barely any code, picoTCP took care of most of it for you!