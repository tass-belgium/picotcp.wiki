picoTCP comes with a handful of examples that run with the help of the picoapp executable. In this section we explore these applications and explain how they work. Since they require picoapp, the code of these examples can not be run standalone and so are solely to give you some insight in featureset of picoTCP.

1. In the /build/test folder you’ll find picoapp.elf and its IPv6 equivalent picoapp6.elf.    
1. You can run examples from the ./test/examples/ folder with a TUN device. Try ping with      
   ```
   $sudo ./picoapp.elf --tun myTUN:192.168.13.37:255.255.255.0 --app ping:192.168.13.37
   ```
1. You can use VDE (Virtual Distributed Ethernet) as well, try the udp echo example with    
   ```
   $./picoapp.elf --vde pic0:/tmp/pic0.ctl:10.40.0.3:255.255.255.0 -a udpecho:10.40.0.3:6667:6667:1400
   ```

When looking at the source code of the examples bear in mind they support on **picoapp.c** for basic functionality. To see how the stack is initialized and how the loop is maintained take a closer look at **picoapp.c** as well!
# Ping example analysis