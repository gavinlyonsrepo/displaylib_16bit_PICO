# NV3007 Readme

## Table of contents

* [Overview](#overview)
* [Test](#test)
* [Software](#software)
  * [User Options](#user-options)
    * [SPI SPEED + TYPE](#spi-speed--type)
    * [GPIO](#gpio)
    * [Screen size](#screen-size)
    * [Screen offsets](#screen-offsets)
  [Panel selection](#panel-selection)
* [Hardware](#hardware)

---

## Overview

* Name: NV3007
* Description:

C++ Raspberry pi PICO  library for a TFT SPI LCD, NV3007 Driver IC.

NV3007 is a single-chip driver for 262,144-color, a-Si TFT liquid crystal display
with maximum resolution of 168(RGB)x428 dots. It contains 252-channel source driver,
a 24-channel GIP driver which used for dual-gate control, 161,784-byte GRAM for
graphic display data, internal precise power supply circuit which supports full color, 8-color display mode and sleep mode.

1. Power modes, Invert, Scroll, Rotate, Bitmaps supported.
2. Hardware & software SPI
3. Supports the 1.65 inch and 2.79 inch NV3007 panels, both 142x428, see [Panel selection](#panel-selection)
4. PICO C++ SDK library.
5. 16 ASCII fonts included, fonts can easily be removed or added.
6. Advanced graphics class included.
7. Advanced frame buffer mode included.
8. Bitmaps supported: 1, 8 and 16 bit.
9. Sprites supported.
10. [DataSheet](https://www.buydisplay.com/download/ic/NV3007.pdf)
11. Donations Welcome: [![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/paypalme/whitelight976)

## Test

There are example files included. User picks the one they want
by editing the CMakeLists.txt :: add_executable(${PROJECT_NAME}  section.
Comment in one path and one path only.
Only one example is included at the moment, more will be added in next version. See other displays that use graphics library for more examples and API documentation.

| Filename | Function | Note |
| --- | --- | --- |
| hello | Hello world portrait | --- |

## Software

### User Options

In the main.cpp example files. There are  sections in "Setup()" function
where user can make adjustments to select for SPI type used, PCB type used and screen size.

0. USER OPTION 0 SPI_SPEED + TYPE
1. USER OPTION 1 GPIO
2. USER OPTION 2 SCREEN SECTION
3. USER OPTION 3 OFFSET'S

#### SPI SPEED + TYPE

Here the user can pass the SPI Bus freq in kiloHertz, Currently set to 8 Mhz.
Max SPI speed on the PICO is 62.5Mhz.
There is a file with SPI test results for the FPS tests in extra/doc folder.
2nd parameter is the SPI interface(spi0 spi1 etc).

If users wants software SPI just call this method
with just one argument for the optional GPIO software uS delay,
which by default is zero. Setting this higher can be used to slow down Software SPI
which may be beneficial in  some setups.

#### GPIO

The 5 GPIO pins used, the clock and data lines must be the clock and data lines
of spi interface chosen in option 0 if using hardware SPI.

#### Screen size

In the main.cpp file, in USER OPTION 2 .
User can adjust Display size (width & height) in pixels,
and colour order (RGB or BGR)

#### Screen offsets

The NV3007 has a fixed GRAM (VRAM) of 168 x 428 pixels.
The known display panels are narrower than the GRAM, so the visible area does not start at column 0 of the GRAM. These truncated displays require an offset. The panel size and the offsets are both configurable
in case other panel sizes appear on the market.
Known display types on the market with the NV3007 controller:

| Display Type | VRAM size (fixed) | Panel size setup (WbyH) | Offsets (col, row) |
| --- | --- | --- | --- |
| 142x428 Truncated 1.65 inch | 168 x 428 | 142 , 428 | 12 , 0 |
| 142x428 Truncated 2.79 inch | 168 x 428 | 142 , 428 | 12 , 0 |

Both panels use the same size and offsets, the panel type itself is chosen
in the header, see [Panel selection](#panel-selection).
Why 12? The 142 pixel wide pane lsits in 168 VRAM columns, so 26 columns are unused. They are not split equally: 12 are to the left of the panel and 14 to the right. Set the offsets **once**, using the portrait (rotation 0) values, then change the rotation at any time with TFTsetRotation. The library works out the offsets for the other rotations.

```cpp
uint8_t X_Offset = 12; // columns before the panel in portrait
uint8_t Y_Offset = 0;  // rows before the panel in portrait
myTFT.TFTsetPanelOffset(X_Offset, Y_Offset);
myTFT.TFTNV3007Initialize();
myTFT.TFTsetRotation(myTFT.Degrees_0);
```

1. Call TFTsetPanelOffset before the init function. If it is called after init,
the new values are only used at the next TFTsetRotation call.
2. The defaults are 12 and 0, so for the two known panels the call can be left out.
3. The offsets are checked at init, if the panel size plus the offset does not fit in the
168 x 428 VRAM, the values are corrected and a warning is printed in debug mode.

| Rotation | MADCTL | X start | Y start | Values for 142x428, offsets (12, 0) |
| --- | --- | --- | --- | --- |
| 0 | none | col offset | row offset | X = 12, Y = 0 |
| 90 | MX, MV | row offset | 168 - width - col offset | X = 0, Y = 14 |
| 180 | MX, MY | 168 - width - col offset | 428 - height - row offset | X = 14, Y = 0 |
| 270 | MY, MV | 428 - height - row offset | col offset | X = 0, Y = 12 |

Width and height are the portrait panel size passed at setup (142 and 428).

[![ offsets pic](https://github.com/gavinlyonsrepo/NV3007_LTSM/blob/main/extras/images/nv3007_offsets.png)](https://github.com/gavinlyonsrepo/NV3007_LTSM/blob/main/extras/images/nv3007_offsets.png)

### Panel selection

The NV3007 comes in two known versions that use the same controller
and have the same pixel size (142x428), but they need **different init sequences**
(gamma, power, GOA and source control values differ). The two panels also share the
same GRAM size and the same offsets, so only the init sequence is panel specific.
Using the init sequence of the wrong panel can give a corrupted picture
(for example blank alternate rows and columns).

The panel is selected at compile time with a define in the library header file
'NV3007_TFT.hpp', so only the init sequence for the selected panel is compiled in.
Define exactly ONE panel:

| Define | Panel | Pixel size |
| --- | --- | --- |
| NV3007_PANEL_165 (default) | 1.65 inch | 142x428 |
| NV3007_PANEL_279 | 2.79 inch | 142x428 |

```cpp
#define NV3007_PANEL_165  // 1.65 inch, buydisplay TFTM1.65-2
//#define NV3007_PANEL_279  // 2.79 inch, buydisplay TFTM2.79-2
```

## Hardware

[![ display pic ](https://github.com/gavinlyonsrepo/NV3007_LTSM/blob/main/extras/images/nv3007all.jpg)](https://github.com/gavinlyonsrepo/NV3007_LTSM/blob/main/extras/images/nv3007all.jpg)

Connections as setup in main.cpp test file.

| Pin desc | HW SPI |
| --- | --- |
| GND Ground | GND |
| VCC | 3.3 VCC |
| SCL Clock | GPIO 18 |
| SDA Data in | GPIO 19 |
| RST Reset | GPIO 4 |
| DC Data or command | GPIO 3 |
| CS Chip select | GPIO 2 |
| BL Backlight | VCC thru resistor |

1. This is a 3.3V logic device do NOT connect the I/O logic lines to 5V logic device.
2. SW SPI pick any GPIO you like , HW SPI SCLK and SDA will be tied to spio interface.
3. Backlight on/off control is left to user.
4. If no Reset pin present: pass -1 as argument for Reset pin number in SetupGPIO()functions
5. To operate without CS pin: pass -1 as argument for CS pin number in SetupGPIO()function and ground the CS pin on device side.
