Complex Device Driver design

A complex device driver is only written once for any device, chip etc.
It can be used in/on any platform without any modification.

A CDD uses the API to communitate with the hardware, NOT the MCAL!

A CDD can be directly accessed and instanciated by the application, no problem with that.

Imagine you have a SPI chip for driving a bunch of LEDs. And on your board you have four of them connected to differend SPI busses.


// base class of all CDDs
class cdd
{
  cdd() { }

  // init the device - must be called!
  virtual void init() = 0;

  // deinit the device
  virtual void deinit() = 0;
}

class my_spi_device : public cdd
{
  my_spi_device(std::uint8_t spi_channel)
  {
    spi_channel_ = spi_channel;  // save the channel
  }

  void init()
  {
    // using the api to access the harware
    // prepare and setup init_data_job
    api::spi::send_msg_sync(spi_channel_, init_data_job);
  }

  // set the output to given value
  bool set_output(std::uint8_t output_nr, bool value);

  // returns the error status of the output
  bool get_error(std::uint8_t output_nr);
}