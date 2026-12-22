# Changelog

* Version 1.5 Repository created  November 2022
  * Port of my Raspberry pi library ST7735_TFT_RPI version 1.5 ,
  * [Github URL LINK](https://github.com/gavinlyonsrepo/ST7735_TFT_RPI)

* Version 1.6 April 2023
  * Minor update.
  * Doxygen Style Comments added, so an automated API can be created.
  * Refactor, enums placed inside the  relevant Class. Font and BMP data moved to cpp files.

* Version 1.7.0 November 2023
  * Github pull request no 1 merged.
  * Hello world example added.
  * Font's number 9 & 10 added.

* Version 1.7.1 Jan 2024
  * Added fonts 11 & 12
  * Enhanced error handling on text and bitmap functions.
  * Increased Fonts 7&8 to 14 characters from 11.

* Version 1.7.2 Dec 2024
  * Added Sprite function as per github issue 5.
  * Replaced use of Malloc with row by row buffer writes.
  * Refactored fillRectangle to fillRectBuffer.

* Version 2.0.0 Mar 2025
  * Changed project name from ST7735_TFT_PICO to displaylib_16_PICO.
    The project will now support any 16-bit graphic display, that can be added.
  * Added support for ILI9341 & ST7789 TFT LCD , SSD1331 OLED.
  * Added new font system, see font readme for details.
  * Added advanced graphics mode.
  * Added support for 8-bit images(RRRGGGBB). These take up much less space
    in memory at expense of color resolution.

* Version 2.1.0 April 2025
  * Added Frame buffer mode, see github issue 8 for more details.

* Version 2.2.0 May 2025
  * Added support for GC9A01 TFT LCD.

* Version 2.3.0 June 2025
  * Added support for optional CS pin on displays, see github issue 9 for more details.
  * Added frame buffer example for SSD1331 OLED & ST7789 TFT LCD.

* Version 2.3.2 September 2025
  * Added read diagnostic function for ILI9341 display.
  * Fixed a minor bug in the ST7735 demo example.

* Version 2.4.0 February 2026
  * Added support for GC9D01 TFT LCD.
  * Software reset bug in ili9341 fixed, see github issue 12 for more details.

* Version 2.5.0 April 2026
  * Added getters for font width and height, see github issue 13 for more details
  * Adjusted print usage function so works with rp2350 Risc V, see github issue 14
  * Added 4 bit colour bitmap function
  * Added support for GC9107 TFT LCD.

* Version 2.6.0 May 2026
  * GC9D01
    * Added Support for 50x160 single gate display
    * Added Support for 60x160 single gate display
    * Added two new parameters to TFTInitScreenSize() :portrait Column start offset
    & portrait Row start offset required for new displays added.
    * Enum 'Resolution_e' adjusted & marco section user options added to gc9d01.hpp
  * GC9107
    * Added function TFTsetPanelOffset to set and calculate required offsets
    internally in the library. Examples adjusted for new function.
  * Get codebase to pass cppcheck and add cppcheck CI workflow
  * STT735 addded support for 80x160 varient (see github issue #15)

* Version 2.7.0 July 2026
  * Minor update brought in PR #16 & PR #17 from github.
  * See PR #16 on github: Added new font.
  * See PR #17 on github: Fixed (-1,-1) pixel offset in drawSpriteData()
    and the buffered branch of
    drawBitmap16Data() (dislib16_ADVANCED_SCREEN_BUFFER_ENABLE),
    Sprites and buffered 16-bit bitmaps were previously drawn one pixel up
    and to the left of the requested (x,y) origin. They now land exactly on
    the coordinate passed in.
    Breaking change: if your code was compensating for the old offset
    (e.g. passing x+1, y+1 to land where you wanted), remove that
    compensation — the origin is now correct as documented.

* Version 2.8.0 November 2026
  * Added support for NV3007 TFT LCD.

* Version 2.8.1 December 2026
  * Changed _speedSPIKHz from uint16_t to uint32_t see github issue #18
  * [link](https://github.com/gavinlyonsrepo/displaylib_16bit_PICO/issues/18)
  * uint16_t overflow in _speedSPIKHz for SPI speeds > 65.535 MHz on Pico 2 (RP2350)
