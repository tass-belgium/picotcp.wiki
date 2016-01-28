### Intro
We will be showing how to write a very simple Ethernet device driver.

Before you start, please read the page on the architecture of device drivers first:

[Device Drivers] (Device-Drivers)

# External interface
A device driver exposes at minimum one API call to the user: The **create** function.

The amount of parameters may vary, depending on the kind of driver you are writing.

```C
struct pico_device *pico_eth_create(char *name, uint8_t *mac);
```

A destroy function is optional, as explained in the [Device Drivers] (Device-Drivers) architecture page.

## Device initialization

In the create function you should:

1. Create a new device struct
1. Initialize the hardware
1. Attach function your drivers' function pointers to the picoTCP device
1. Register the device in picoTCP
1. Return a pointer to the device struct

### 1. Create a new device struct
picoTCP provides a pico_device struct, that should be allocated, and registered.
It can be extended (wrapped in your own struct) if needed.

```C
struct pico_device* eth_dev = PICO_ZALLOC(sizeof(struct pico_device));
if(!eth_dev) {
	return NULL;
}
```

### 2. Initialize the hardware
This is device-specific. It could be a call to some HAL or BSP provided by the board manufacturer. E.g.:
```C
BSP_ethernet_init(ETH_BASE, ETH_OPTION_1 | ETH_OPTION_2);
BSP_ethernet_set_mac(ETH_BASE, mac);
BSP_ethernet_enable(ETH_BASE);
```

### 3. Attach function pointers
A device driver needs at least a function for sending, and a function for receiving packets.
In this case we use the polling option for receiving packet.
This means we must implement a ```send``` and ```poll``` function (implementation below) and attach them to the right function pointers:

```C
eth_dev->send = driver_eth_send;
eth_dev->poll = driver_eth_poll;
```

### 4. Register the device in picoTCP
Once initialization went fine, you should register the new device in picoTCP.

```C
if( 0 != pico_device_init((struct pico_device *)eth_dev, name, mac)) {
    dbg ("Device init failed.\n");
    PICO_FREE(eth_dev);
    return NULL;
}
```

### 5. Return a pointer to the device struct
If initialization fails, return a NULL pointer; otherwise, return a pointer to the newly allocated device struct.
```C
return eth_dev;
```

###The complete pico_eth_create function
```C
struct pico_device *pico_eth_create(const char *name, const uint8_t *mac)
{
    /* Create device struct */
    struct pico_device* eth_dev = PICO_ZALLOC(sizeof(struct pico_device));
    if(!eth_dev) {
        return NULL;
    }

    /* Initialize hardware */
    BSP_ethernet_init(ETH_BASE, ETH_OPTION_1 | ETH_OPTION_2);
    BSP_ethernet_set_mac(ETH_BASE, mac);
    BSP_ethernet_enable(ETH_BASE);

    /* Attach function pointers */
    eth_dev->send = driver_eth_send;
    eth_dev->poll = driver_eth_poll;

    /* Register the device in picoTCP */
    if( 0 != pico_device_init((struct pico_device *)dev_eth, name, mac)) {
        dbg("Device init failed.\n");
        PICO_FREE(stellaris);
        return NULL;
    }

    /* Return a pointer to the device struct */ 
    return (struct pico_device *)dev_eth;
}
```

## Sending and receiving
Two more functions are required:
* Sending packets
* Receiving packets

### Sending packets
The stack will call the eth_dev->send function pointer, to put packets on the network.
```C
pico_eth_send()
{
}
```

### Receiving packets
The stack will poll for new packets using eth_dev->poll.
```C
pico_eth_poll()
{
}
```

