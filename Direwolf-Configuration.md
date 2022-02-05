In order to configure Direwolf for proper operation, you need to select the correct GPIO pins and audio device.

Make sure to have already completed the Armbian Hardware Setup, prior to configuring Direfolf.


# GPIO Configuration 

If you install the WiringNP package customized for Armbian, you will get a pinmap on the NanoPi Duo 2 that looks like:

```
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

PTT uses GPIOL11, and the CD LED uses GPIOG11. Per the above, these are translated to "Broadcom" (this isn't a Broadcom chip) pins 363 and 203, respectively.

As such, to enable them in Direwolf, you need to configure your PTT and CD settings as follows in `direwolf.conf`:

```
# On Linux, you can also use general purpose I/O pins if
# your system is configured for user access to them.
# This would apply mostly to microprocessor boards, not a regular PC.
# See separate Raspberry Pi document for more details.
# The number may be preceded by "-" to invert the signal.
#

# Configured for Wolf-Pi
PTT GPIO 363

# The Data Carrier Detect (DCD) signal can be sent to the same places
# as the PTT signal.  This could be used to light up an LED like a normal TNC.

#Configured for Wolf-Pi
DCD GPIO 203
```

In addition, you will note that if you wanted to use GPIOA15 (COS input), that would be BCM Pin 15 to most software. Same with GPIOA14 and GPIOA16, they are mapped directly too.


# Audio Configuration

The Alsa device name for the sound card is `plughw:0,0`, so the configuration in `direwolf.conf` would be:

```
# Linux ALSA is complicated.  See User Guide for discussion.
# To use something other than the default, generally use plughw
# and a card number reported by "arecord -l" command.  Example:

ADEVICE  plughw:0,0
```

