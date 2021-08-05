# NuttX Support for Rapid Control Applications Development with pysimCoder
This page contains information about project [NuttX Support for Rapid Control Applications Development with pysimCoder](https://summerofcode.withgoogle.com/projects/#4867567685992448) applied by Michal Lenc for 2021 [Google Summer of Code](https://summerofcode.withgoogle.com/) under [The Apache Foundation](https://www.apache.org/). The mentors of this project are Roberto Bucher, Pavel Píša and Brennan Ashton. In depth week by week update, including problems and demonstrations, can be found in NuttX Github issue [GSoC: NuttX support for pysimCoder (info thread)](https://github.com/apache/incubator-nuttx/issues/3765). Documentation describing compilation of pysimCoder with NuttX with the representative configurations for target platforms will be presented by the end of GSoC period.

## Project description
Main goal of the project is to integrate and test pysimCoder support for various kinds of drivers supported by NuttX RTOS. The main target platform is iMXRT1060 MCU, but some other platforms (STM32 or RISC-V MCUs) can also be considered for testing and demonstration. The list of planned implementations includes:
* SocketCAN support
* incremental encoder application demonstration with iMXRT MCU
* digital/analog converter and additional block for a test sensor
* multiple channel PWM block (might require further implementation to NuttX driver)
* current sensing support
* and more

## List of commits to pysimCoder and NuttX
This list contains contributions to pysimCoder and NuttX project during GSoC period
* [pysimCoder] [added support for SocketCAN](https://github.com/robertobucher/pysimCoder/pull/6)
* [pysimCoder] [added block for relational operations of two inputs](https://github.com/robertobucher/pysimCoder/commit/5c7c49188018f9292e2e005f2c62f3ab471049e3)
* [NuttX] [added support for GPIO driver to Nucleo F446RE board](https://github.com/apache/incubator-nuttx/pull/3880)
* [pysimCoder] [updated nuttx.tmf to respect linking by both GCC and plane LD](https://github.com/robertobucher/pysimCoder/pull/10)
* [NuttX] [added encoder support for Teensy 4.x](https://github.com/apache/incubator-nuttx/pull/3929)
* [NuttX] [added support for DAC driver to Nucleo F446RE board](https://github.com/apache/incubator-nuttx/pull/3944)
* [pysimCoder] [added support for DHTXX sensor](https://github.com/robertobucher/pysimCoder/pull/11)
* [pysimCoder] [Added support for DAC driver](https://github.com/robertobucher/pysimCoder/pull/12)
* [pysimCoder] [Updated PWM block to support multiple channels](https://github.com/robertobucher/pysimCoder/pull/13)
* [NuttX] [FlexPWM support for iMXRT MCU](https://github.com/apache/incubator-nuttx/pull/3980)
* [NuttX] [boards/arm/imxrt/teensy-4.x: added board level support for GPIO driver](https://github.com/apache/incubator-nuttx/pull/3982)
* [pysimCoder] [Common: Added switch block for two outputs](https://github.com/robertobucher/pysimCoder/pull/14)
* [pysimCoder] [NuttX: Fixed problems when using multiple same blocks](https://github.com/robertobucher/pysimCoder/pull/15)
* [pysimCoder] [Added discrete PID block and TCP Socket TX block](https://github.com/robertobucher/pysimCoder/pull/16)
* [NuttX] [Added Tickless mode support for iMXRT MCU](https://github.com/apache/incubator-nuttx/pull/4138)
* [pysimCoder] [Update nuttx_PWM.c file to support multiple PWM blocks](https://github.com/robertobucher/pysimCoder/pull/20)
* [NuttX] [pwm: add option to break the loops when using multiple PWM channels](https://github.com/apache/incubator-nuttx/pull/4227)
* [NuttX] [adc: add ioctl command to get the number of configured channels](https://github.com/apache/incubator-nuttx/pull/4231)
* [pysimCoder] [NuttX: update PWM and ADC blocks with recently added NuttX functionalities](https://github.com/robertobucher/pysimCoder/pull/21)

## Representative outputs from the project
* [short video demo of DC motor control application](https://www.youtube.com/watch?v=6HlGk3ecPNQ&feature=emb_title) using [BaseBoard for Teensy-4.1 with iMXRT MCU](https://gitlab.com/pikron/projects/imxrt-devel/-/wikis/teensy_bb)

## Meetings
This section contains informations about weekly meetings with project mentors starting the first week of the coding period (meetings before the oficial start of GsoC are not mentioned here). Problems to be discussed on the meeting should also be mentioned here prior to the meeting,
### Meeting 01 – 10. 6. 2021
* presented application for DC motor control with Nucleo F446RE
* discussed ideas about implementing PSD controller block and anti windup block
* discussed the process of implementating NuttX sensors drivers to pysimCoder
* decision to store information about progress and meetings in pysimCoder wiki

### Meeting 02 - 24. 6. 2021
* presented contributions since last meeting (DHT sensor, DAC block, PWM multichannel block and PWM driver for iMXRT)
* discussed the option to create a single block that would control DC motor
* discussed the approach with current sensing testing and demonstration

### Meeting 03 - 1. 7. 2021
* presented implementation of TCPsocketTx block and real time plotter adjustment to receive data over TCP
* discussed the tickless mode options in NuttX configuration
* discussed options of implementing state space controllers 

### Meeting 04 - 8. 7. 2021
* discussed possible aproaches what to do in blocks when initialization fals (current aproach is to close the device and exit the application, but this might not be the best option when the problem occurs only in nonessential block like TCPsocketTX that sends data to the plotter)
* presented changes to nuttx_ADC block (multiple channel output from ADC), discuss implementing some of the ADC parameters (number of channels, resolution) to block parameters
* presented updates regarding the tickless mode for iMXRT MCU

### Meeting 05 - 15. 7. 2021
* presented finisheded tickless mode for iMXRT MCU
* discussed upcoming PMSM demo application

### Meeting 06 - 22. 7. 2021
* discussed recent changes to PWM block and the approach to ADC multichannel block (resulted in adding new ioctl command for ADC driver and terminating loops in PWM drivers when channel number is -1)
* discussed external hardware triggering for ADC

### Meeting 07 - 5. 8. 2021
* discuss NuttX Documentation for pysimCoder integration
* present current progress with PMSM application example