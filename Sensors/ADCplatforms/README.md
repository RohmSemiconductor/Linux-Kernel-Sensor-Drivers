---
permalink: /Sensors/ADCplatforms/
markdownhint: If you're reading the raw-text, you can find the included stuff from the _includes folder. Or, you can head to the pages in https://rohmsemiconductor.github.io/Linux-Kernel-Sensor-Drivers/Sensors/ADCplatforms/
---

# ADC sensor test platform, RRADC

Applications which require deterministic, high speed sampling of ADC data, can use our test platform for evaluating some of our ADCs. The test platform has designed to be easily accessible for everyone, by using some very common and affordable hardware platforms. Currently we provide a Raspberry Pi 4 (referred as RPi4 from now on) based evaluation platform, referred on this page as RRADC (ROHM Raspberry ADC) which can be used together with our BD7910x series of ADCs. The RRADC + BD79703 can be used to achieve 250 KSPS sampling rate with deterministic timing. Sample data and some analysis like FFT can be viewed either on a screen attached to a RPi4, or on another computer connected to RPi4 using ethernet.

## Hardware requirements

- RPi4.
- Either a screen, kyboard and mouse connected to RPi4, or a PC
- Suitable sensor like BD79103 on a break-out board + wires for SPI

## Software requirements

### On RPi4

- RRADC application
- 32-bit Raspbian GNU/Linux. (Raspberry Pi OS)
  Tested using 2-bit Raspbian GNU/Linux 13 Trixie, Debian version 13.6

### On host PC:

- Browser supporting WebGL 2. Any modern browser should do that.

## Usage

### Software Installation

#### Raspberry Pi OS

Install Raspbian on RPi4 as explained [here](https://www.raspberrypi.com/software/operating-systems/). You can use the very handy [RPI imager](https://www.raspberrypi.com/software/). Please select the 32-bit version of the OS.

TIP: You can avoid configuring the IP on the host machine by enabling the link local network on the RPi4. We used procedure described [here](https://rohmsemiconductor.github.io/Linux-Kernel-Sensor-Drivers/ADCplatforms/rpi-link-local-setup/), when we first flashed the RPI OS on SD card. This allowed us to simply connect the to host PC and RPi4 using ethernet cable and then SSH to the target using ssh username@hostname.local to do the RRADC installation. Furthermoer, when the RRADC installation was completed, we were able to use the address 'hostname.local' in host PC browser. ["username and "hostname" were what we set to RPi4 during installation, when the RPI imager asked for them). This was enough to make things work. No further IP or DHCP configuration on host side was needed.

#### RRADC

The RRADC can be installed using the standard apt package manager using following steps:

1. Tell the package manager about ROHM RRADC apt repository

You can download and execute [following script]() for setting up the RRADC apt repository. Connect your RPi4 to the web and run following commands:

```
wget foobarbaz
sudo ./foobarbaz
```

2. Install the RRADC package using apt

```
sudo apt-get install foobarbaz
```

### Hardware connections

Hardware connections are described in this [guide](TBD: Link to a guide document).

## Licenses

The RRADC has components using different licenses:
UI and ADC server: See [License](TBD: Link to generated license text)
DMA/SPI streamer application: [Apache 2 License](https://www.apache.org/licenses/LICENSE-2.0)
DMA/SPI streamer application is developed using information from this [blog](https://iosoft.blog/2020/11/16/streaming-analog-data-raspberry-pi/)

## Issue tracker / support

While the RRADC is provided "as is, without a warranty", we welcome all improvement ideas and bug reports. Please see out [issue tracker](TBD) for known problems.

