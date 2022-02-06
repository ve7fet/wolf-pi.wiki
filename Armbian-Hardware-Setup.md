In order to enable the required peripherals for use, we must do some configuration in Armbian.

We need to get i2C running (to support the ADS1115), 1-Wire running (to support the DS18S20), the audio codec (sound card) enabled, and GPIO running (for PTT/CD).


# Armbian-config

First, we need to enable all the peripherals with `armbian-config`. Run that, and go to System --> Hardware.

Ensure the following peripherals are enabled:

```
analog-codec
i2c0
w1-gpio
```

That will copy the default overlays required in to `/boot/armbian-Env.txt`.

Save/Exit/Reboot.

If you go look at `/boot/armbian-Env.txt`, it should look something like this:

```
verbosity=1
bootlogo=false
console=serial
disp_mode=1920x1080p60
overlay_prefix=sun8i-h3
overlays=analog-codec i2c0 usbhost0 usbhost2 usbhost3 w1-gpio
rootdev=UUID=758769a4-1de2-4a38-9b13-6b48039a065f
rootfstype=ext4
param_w1_pin=PA13
param_w1_pin_int_pullup=0
usbstoragequirks=0x2537:0x1066:u,0x2537:0x1068:u
```

If you want to mess around with other overlays, overlay information is in `/boot/dtb/overlay/README.sun8i-h3-overlays`, which lists the required environment settings/configs.


# Configure the Sound Card

You should have already enabled the sound card (codec) in `armbian-config`. Verify it is there with `aplay -l`.

```
root@nanopiduo2:/boot# aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: Codec [H3 Audio Codec], device 0: CDC PCM Codec-0 [CDC PCM Codec-0]
  Subdevices: 0/1
  Subdevice #0: subdevice #0
```

Now, you need to select the proper capture device... or Direwolf will complain about not being able to open the i/o device. If you get the following message when running Direfolf, **you don't have a capture device selected**:

```
Dire Wolf DEVELOPMENT version 1.7 C (Jan 22 2022)
Includes optional support for:  cm108-ptt

Reading config file direwolf.conf
Audio device for both receive and transmit: plughw:0,0  (channel 0)
Channel 0: 1200 baud, AFSK 1200 & 2200 Hz, A+, 44100 sample rate / 3.
Ready to accept AGW client application 0 on port 8000 ...
Ready to accept KISS TCP client application 0 on port 8001 ...
Audio input device 0 error code -5: Input/output error
Audio input device 0 error code -5: Input/output error
Audio input device 0 error code -5: Input/output error
```

Run `alsamixer`. Hit _<tab>_ to switch to the capture menu. Use the arrow keys to select `Mic1`. Now tap the _<spacebar>_ to select Mic1 as the capture device (it should show up in red now as `Capture`).

Use the _<Esc>_ key to exit from `alsamixer`.

Now, when you run Direwolf, it should stop complaining about it's I/O Error, and start listening to the sound card.


# Configuring 1-Wire

We have already enabled the 1-Wire peripheral/overlay using `armbian-config` above. Now, we need to configure it for proper use.

Open `/boot/armbian-Env.txt` in your favorite text editor.

Default uses PD14 for data and no internal pullup, that pin isn't valid on the Duo 2. We are using an external pullup, and using pin PA13 for 1-Wire. Change `/boot/armbianEnv.txt` to show:

```
param_w1_pin=PA13
param_w1_pin_int_pullup=0
```

**Note:** internal pullup is not recommended for multiple devices, so we use external pullup resistor on data pin, and leave internal to default (0).

Reboot to make the changes effective.

Now, you should have a working 1-Wire device tree:

```
root@nanopiduo2:~$ ls /sys/devices/w1_bus_master1/subsystem/devices/
w1_bus_master1

```

If you add some 1-Wire devices, they should show up here.


# Getting WiringNP (gpio) Working

So, because we are using Armbian, `/sys/class/sunxi_info/sys_info` does not exist. We're gonna have to fake it.

Create /etc/sys_info with the following contents:

```
sunxi_platform    : Sun8iw7p1
sunxi_secure      : normal
sunxi_chipid      : unsupported
sunxi_chiptype    : unsupported
sunxi_batchno     : unsupported
sunxi_board_id    : 8(0)
board manufacturer: FriendlyElec
board_name        : FriendlyElec NanoPi-Duo2
```

Really, the important line is the `sunxi_board_id`.

Go get the WiringNP source:

```
git clone https://github.com/friendlyarm/WiringNP
cd WiringNP/
chmod 755 build
```

Hold yer horses... we need to modify the source...

```
cd wiringPi
vi boardtype_friendlyelec.c
```

Find line 162, and change the path to `/etc/sys_info`.

```
cd..
./build
```

Cross fingers and run `gpio readall`:

```
root@nanopiduo2:~$ gpio readall
 +-----+-----+----------+------+---+-NanoPi-Duo2--+------+----------+-----+-----+
 | BCM | wPi |   Name   | Mode | V | Physical | V | Mode | Name     | wPi | BCM |
 +-----+-----+----------+------+---+----++----+---+------+----------+-----+-----+
 |     |     |       5v |      |   |  1 || 2  | 0 | ALT5 | GPIOA5   | 15  | 5   |
 |     |     |       5v |      |   |  3 || 4  | 0 | ALT5 | GPIOA4   | 14  | 4   |
 |     |     |     3.3v |      |   |  5 || 6  |   |      | 0v       |     |     |
 |     |     |       0v |      |   |  7 || 8  | 0 | ALT5 | GPIOA11  | 13  | 11  |
 | 363 |  18 |  GPIOL11 |   IN | 0 |  9 || 10 | 0 | ALT5 | GPIOA12  | 12  | 12  |
 | 203 |  16 |  GPIOG11 |  OUT | 0 | 11 || 12 | 1 |   IN | GPIOA13  | 3   | 13  |
 |     |     |  USB-DM3 |      |   | 13 || 14 | 0 |  OFF | GPIOA14  | 2   | 14  |
 |     |     |  USB-DP3 |      |   | 15 || 16 | 1 |  OUT | GPIOA16  | 0   | 16  |
 |     |     |  USB-DM2 |      |   | 17 || 18 | 0 |  OFF | GPIOA15  | 7   | 15  |
 |     |     |  USB-DP2 |      |   | 19 || 20 | 0 |      | GPIOG7   | 9   | 199 |
 |     |     |  EPhyRXN |      |   | 21 || 22 | 0 |  OFF | GPIOG6   | 8   | 198 |
 |     |     |  EPhyRXP |      |   | 23 || 24 |   |      | CVBS     |     |     |
 |     |     |  EPhyTXN |      |   | 25 || 26 |   |      | LineOutL |     |     |
 |     |     |  EPhyTXP |      |   | 27 || 28 |   |      | LineOutR |     |     |
 |     |     | EPhyLinK |      |   | 29 || 30 |   |      | MIC_P    |     |     |
 |     |     |  EPhySPD |      |   | 31 || 32 |   |      | MIC_N    |     |     |
 +-----+-----+----------+------+---+----++----+---+------+----------+-----+-----+
 | BCM | wPi |   Name   | Mode | V | Physical | V | Mode | Name     | wPi | BCM |
 +-----+-----+----------+------+---+-NanoPi-Duo2--+------+----------+-----+-----+
```


# Accessing the ADS1115

Check that the i2c bus shows up in `/dev`:

```
root@nanopiduo2:~# ls /dev/i2c*
/dev/i2c-0
```

Now, run `i2cdetect`:

```
root@nanopiduo2:~# i2cdetect -y 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- 48 -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

There it is, at address 0x48, where it should be.

From here, it is up to you how you want to access it.

One suggestion is to head over and grab the code from [https://github.com/sanjuruk/ADS1X15_TLA2024_Linux](https://github.com/sanjuruk/ADS1X15_TLA2024_Linux) and test with that. Compiling the code and running the `SingleEnded` example should yield something like:

```
root@nanopiduo2:~/ADS1X15_TLA2024_Linux/examples/singleEnded# ./SingleEnded
Example for reading single ended readings!
Getting single-ended readings from AIN0..3
ADC Range: +/- 6.144V (1 bit = 3mV/ADS1015, 0.1875mV/ADS1115)
AIN0: 0
AIN1: 2688
AIN2: 2800
AIN3: 2816
```

There are also Python options out there.

You may wish to do down the Adafruit road. Do a `pip3 install Adafruit_ADS1x15` to install the Adafuit Python modules. That should put them in `/usr/local/lib/python3.9/dist-packages/Adafruit_ADS1x15/`.

This should work to talk to the ADS1115:

```
#!/usr/bin/python3
# Simple demo of reading each analog input from the ADS1x15 and printing it to
# the screen.
# Author: Tony DiCola
# License: Public Domain
import time

# Import the ADS1x15 module.
import Adafruit_ADS1x15


# Create an ADS1115 ADC (16-bit) instance.
#adc = Adafruit_ADS1x15.ADS1115()

# Or create an ADS1015 ADC (12-bit) instance.
#adc = Adafruit_ADS1x15.ADS1015()

# Note you can change the I2C address from its default (0x48), and/or the I2C
# bus by passing in these optional parameters:
adc = Adafruit_ADS1x15.ADS1115(address=0x48, busnum=0)

# Choose a gain of 1 for reading voltages from 0 to 4.09V.
# Or pick a different gain to change the range of voltages that are read:
#  - 2/3 = +/-6.144V
#  -   1 = +/-4.096V
#  -   2 = +/-2.048V
#  -   4 = +/-1.024V
#  -   8 = +/-0.512V
#  -  16 = +/-0.256V
# See table 3 in the ADS1015/ADS1115 datasheet for more info on gain.
GAIN = 1

print('Reading ADS1x15 values, press Ctrl-C to quit...')
# Print nice channel column headers.
print('| {0:>6} | {1:>6} | {2:>6} | {3:>6} |'.format(*range(4)))
print('-' * 37)
# Main loop.
while True:
    # Read all the ADC channel values in a list.
    values = [0]*4
    for i in range(4):
        # Read the specified ADC channel using the previously set gain value.
        values[i] = adc.read_adc(i, gain=GAIN)
        # Note you can also pass in an optional data_rate parameter that controls
        # the ADC conversion time (in samples/second). Each chip has a different
        # set of allowed data rate values, see datasheet Table 9 config register
        # DR bit values.
        #values[i] = adc.read_adc(i, gain=GAIN, data_rate=128)
        # Each value will be a 12 or 16 bit signed integer value depending on the
        # ADC (ADS1015 = 12-bit, ADS1115 = 16-bit).
    # Print the ADC values.
    print('| {0:>6} | {1:>6} | {2:>6} | {3:>6} |'.format(*values))
    # Pause for half a second.
    time.sleep(0.5)
```

Make it executable, and run it:

```
root@nanopiduo2:~# ./simpletest.py
Reading ADS1x15 values, press Ctrl-C to quit...
|      0 |      1 |      2 |      3 |
-------------------------------------
|      0 |   4352 |   4400 |   4480 |
|      0 |   4352 |   4400 |   4464 |
|      0 |   4352 |   4368 |   4464 |
|      0 |   4352 |   4368 |   4448 |
|      0 |   4352 |   4400 |   4464 |
|      0 |   4336 |   4368 |   4480 |
|      0 |   4336 |   4368 |   4416 |
|      0 |   4368 |   4384 |   4432 |
^CTraceback (most recent call last):
  File "/root/./simpletest.py", line 54, in <module>
    time.sleep(0.5)
KeyboardInterrupt
```

Then look in the `telemetry-toolkit` in the Direwolf source for some ideas on how to pull telemetry from the ADS1115. You will probably find that the Python script to poll the ADC is broken, so try this instead:

```
#!/usr/bin/python3

# Part of Dire Wolf APRS Telemetry Toolkit, WB2OSZ, 2015
#
# Updated 2022/02/05 VE7FET to use current Python3 Adafruit ADS1x15 libraries.

import time, signal, sys
from Adafruit_ADS1x15 import ADS1x15

# Choose a gain of 1 for reading voltages from 0 to 4.09V.
# Or pick a different gain to change the range of voltages that are read:
#   2/3 = +/-6.144V *
#     1 = +/-4.096V *
#     2 = +/-2.048V
#     4 = +/-1.024V
#     8 = +/-0.512V
#    16 = +/-0.256V
# See table 3 in the ADS1015/ADS1115 datasheet for more info on gain.
#
# *This parameter expresses the full-scale range of the ADC scaling. Do NOT apply 
# more than VDD + 0.3 V to the analog inputs of the device.
# 
# Set ADC full scale to 4096mV (even though we can only use up to 3600mV)
gain = 1

# Select the sample time/data_rate, samples per second.
# Longer is better to average out noise.
#
#Supported data_rates:
#ADS1015     ADS1115
#128         8
#250         16
#490         32
#920         64
#1600        128
#2400        250
#3300        475
#            860
#
data_rate = 64

# Set this to ADS1015 or ADS1115 depending on the ADC you are using!
# Specify the address and bus number (0 or 1) manually, to avoid guessing. The default
# address is usually 0x48, but the busnum will depend on how your device is configured,
# and which i2c bus you are using.
#
# adc = ADS1x15.ADS1115(address=0x48, busnum=0)
# adc = ADS1x15.ADS1015(address=0x48, busnum=0)
adc = ADS1x15.ADS1115(address=0x48, busnum=0)

# Values for voltage divider on ADC input.
# r5 is the resistor from the raw input to the ADC pin in ohms
# r6 is the resistor from the ADC pin to ground in ohms
r5 = 10000.
r6 = 3740.

# Read channel 0 in single-ended mode using the settings above
# and convert to voltage based on voltage divider resistors.
#volts = adc.read_adc(channel, gain, data_rate) * 0.001 * (r5+r6) / r6
volts = adc.read_adc(2, gain, data_rate) * 0.0001 * (r5+r6) / r6

# Calibration correction specific to my hardware.
# (multiply by expected value, divide by uncalibrated result.)
#
# Comment out this line, run to take a sample, and use that for the 
# uncalibrated result. Measure the actual input with a DVM, and use 
# that for the expected result. Put both in the formula below, and un-comment.
#volts = volts * expected / uncalibrated
#volts = volts * 13.900 / 11.063

# Print calibrated result.
print("%.3f" % (volts))
```
