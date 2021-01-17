During my time with the SEAL Kit hardware, I've had the opportunity to take it apart to examine it in more detail.  There is one board in particular which is important for the purpose of creating modern SEAL Kit software.

## USB-6008 Board
This is the USB board inside the SEAL Kit.  Below is a photo for reference.

![USB-6008 Board in SEAL Kit](https://user-images.githubusercontent.com/34612646/102170287-d9592e80-3e48-11eb-8fc4-3c6806391332.jpg)

This board is responsible for communicating with the SEAL Kit.  In order to develop this software we must have a thorough understanding of how to communicate with this board.  As time progresses this wiki will be updated to reflect new developments in our understanding on how to communicate with this board.

Below is a set of resources which will be useful in better understanding this board.

### Detailed Technical Information
```
Bus 004 Device 056: ID 3923:71d6 National Instruments Corp.
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x3923 National Instruments Corp.
  idProduct          0x71d6 
  bcdDevice            1.04
  iManufacturer           1 National Instruments
  iProduct                2 USB DAQ
  iSerial                 3 xxxxxxxx
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           46
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           4
      bInterfaceClass         0 (Defined at Interface level)
      bInterfaceSubClass      0 
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               5
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               5
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               5
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               5
Device Status:     0x0000
  (Bus Powered)
```
(source: https://sigrok.org/wiki/NI_USB-6008/Info)

### Schematic/Pinout of USB 6008OEM
![Schematic of USB 6008OEM](https://zone.ni.com/images/reference/en-XX/help/370466AH-01/6008_6009_pinout.gif)

### Resources
* National Instruments USB-6008 Product Page: https://www.ni.com/en-us/support/model.usb-6008.html
* USB-6008 Specifications: https://www.ni.com/pdf/manuals/375295c.pdf
* Info about AI-FIFO: https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)
* What is a Driver: https://docs.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/what-is-a-driver-
* NI-DAQmx 20.1 Documentation: https://www.ni.com/documentation/en/ni-daqmx/20.1/manual