# photo-writer

A single web page that turns a photo into a short text for a 2.13" 250x122 black/white
e-paper module (PIXPAPER-213-M). Write the text to an NFC tag with a free phone app, and
the board shows the photo. No custom app and no computer needed.

Photos never leave the device. The page has no upload code, and its Content-Security-Policy
(`connect-src 'none'`) makes the browser block network requests from its scripts.

## Architecture

![Architecture: the phone turns a photo into text and writes it over NFC to the ST25DV tag on the X-NUCLEO-NFC07A1, the MCXN236 reads the tag over I2C and drives the PIXPAPER-213-M over SPI](images/architecture.svg)

The NFC07A1 is an Arduino shield that sits on top of the FRDM board. The MCU reads the tag
once at power-on or reset.

## Wiring

FRDM-MCXN236 with the X-NUCLEO-NFC07A1 plugged onto its Arduino headers. The panel wires
go into the sockets on top of the NFC07A1. Unplug USB before wiring.

![Wiring: BUSY to D7, RST# to D8, DC# to D9, CS# to D10, MOSI to D11, SCK to D13, GND to the GND next to D13, VCC to AREF](images/wiring.svg)

- Leave D12 open. It is the GPO output of the ST25DV.
- The NFC tag needs no wires. It uses I2C on D14/D15 (SDA/SCL) through the headers.

AREF works as VCC here because the FRDM-MCXN236 ties it to the 3.3 V analog supply of the MCU.
Other boards may not, so use their 3V3 pin instead.

## Use

1. Open https://www.open-ep.org/nfc-epaper/photo-writer/ on the phone and choose or take a photo.
2. Adjust the crop and the black/white threshold, then press "Copy text".
3. In NFC Tools: Write, delete old records, Add a record, Text, paste, OK.
4. Lay the board flat and rest the phone on it, with the phone's NFC antenna over the NFC07A1
   coil. The antenna is at the top of the back on an iPhone, and usually near the middle of the
   back on Android.
5. Press Write and do not move the phone until it reports success. Long writes fail when the
   phone is hand-held.
6. Reset or power-cycle the board. The new picture appears after about 6 seconds.

If the panel stays white, the write was interrupted. Write again.

The page is in English by default and can switch to Traditional Chinese or Japanese. Add
`?lang=zh-Hant` or `?lang=ja` to the address to open it in that language.

## Tested with

- FRDM-MCXN236 + X-NUCLEO-NFC07A1 (ST25DV64KC) + PIXPAPER-213-M, running a Zephyr reader firmware
- iPhone with NFC Tools. Android should work the same way but has not been tested yet.

The board needs firmware that decodes the format below. That firmware is not in this repository yet.

## Format

The tag holds one NDEF Text record:

| Prefix | Content after the prefix |
|---|---|
| `EPD2:` | base64( width u16 BE, height u16 BE, raw DEFLATE (RFC 1951) of the rows ) |
| `EPD1:` | base64( width u16 BE, height u16 BE, PackBits of the rows ) |

Rows go top to bottom, `ceil(width / 8)` bytes each, MSB first, 1 = white.
`EPD2:` is the default. The page falls back to `EPD1:` when the browser has no
`CompressionStream("deflate-raw")`.
