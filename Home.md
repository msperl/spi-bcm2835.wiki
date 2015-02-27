Welcome to the spi-bcm2835 wiki!

Observations on the situation with the current drivers 
(as of [rpi-linux-690878e2](https://github.com/raspberrypi/linux/tree/690878e23a8b7a7625514da6d9b005b5c7d178b3))
  * [spi-bcm2708](spi_bcm2708situation)
  * [spi-bcm2835](spi_bcm2835situation)

Things to do
  * [X] import drivers from [rpi-linux-690878e2](https://github.com/raspberrypi/linux/tree/690878e23a8b7a7625514da6d9b005b5c7d178b3)
  * [X] instrument drivers with debugpins for analysis via a logic-analyzer (d5b7f99)
  * [X] implement LoSSI/9-bit mode in spi-bcm2835 (ab3f074)
    *  [ ] test with a device
  * [X] improvement of CS down to TX-delay due to interrupt latencies (edc58bd)
  * [X] improvement of TX/RX to the max amount that the device says it can handle (deviate from the documentation for interrupt-driven) - (acfceb0)
  * [ ] implement Real Time priorities for spi-cbm2835
  * [ ] span the transfer of bytes in different spi_xfers in interrupt without any wake-up of a thread and the corresponding scheduling delays
  * [ ] fix inverse polarity issues - this may mean also arbitrary CS support and not only CS0/CS1/CS2!
  * [ ] support arbitrary Clock dividers - not only power of 2 as stated in the official documentation
  * [ ] implement DMA transfers for longer chunks (maybe >64 bytes)
  * [ ] full blown pipelined DMA implementation using dma-fragments
     * note to make this work efficiently we may need the "spi_optimize" in the core...
  * [ ] upstream all of those
  * [ ] get the official RPI kernel to support/use the spi-bcm2835 as their default SPI driver
