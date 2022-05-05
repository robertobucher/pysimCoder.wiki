PysimCoder is an open source rapid control prototyping development tool. It can be used to generate a real time code for various targets.

## Supported Targets

* Linux (with or without preempt-rt) on PC, Raspberry PI and [MicroZed APO board](https://cw.fel.cvut.cz/b202/_media/courses/b35apo/en/semestral/mz_apo-datasheet-en.pdf)
* [NuttX RTOS](https://nuttx.apache.org/)
* [BRIKI card](https://www.meteca.org/)
* STM32H7
* Arduino Firmata
* TOS1A

## Communication

PysimCoder can send data to outer world (or receive data) with several options.

* [Silicon Heaven Infrastructure](https://github.com/robertobucher/pysimCoder/wiki/Silicon-Heaven-Support) support
* TCP/UDP blocks in block diagram
* Serial communication blocks
* Save/read from file