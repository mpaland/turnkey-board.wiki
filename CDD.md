#Complex Device Driver design

The idea behind the complex device driver design is to write the driver code for any device, chip etc. only **once**!
The CDD can be used in/on any platform without any modification. It has a device specific interface and uses the mcal interface to communicate with the hardware.

A CDD is a class which is instanciated in the cust area. Necessary communication types, ports etc. are given in the according ctor.
Or a CDD can be directly accessed and instanciated by the application, no problem with that.

## Example
Imagine you have SPI chips for driving a bunch of LEDs. On your board are four chips connected to differend SPI busses.

To use the standard LED API functions, the cust area maps the SPI driver chips the according LED IDs.

`// create 4 devices`
`cdd_spi my_spi_device1(1);  // SPI channel 1`
`cdd_spi my_spi_device2(2);  // SPI channel 2`
`cdd_spi my_spi_device3(3);  // SPI channel 3`
`cdd_spi my_spi_device4(4);  // SPI channel 4`

`led_on(std::uint8_t id)`
`{`
  `if (id < 8) {`
    `my_spi_device1.set_bit(id, true);`
  `}`
`}`
