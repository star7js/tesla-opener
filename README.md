# Tesla Charging Port Opener

A browser-based tool that opens Tesla charging ports using a [HackRF One](https://greatscottgadgets.com/hackrf/one/) software-defined radio. No drivers or native software required — it runs entirely in the browser via [WebUSB](https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API).

**[Try the live demo](https://xakcop.com/tesla-opener)**

## How It Works

The app transmits an ASK/OOK (Amplitude Shift Keying / On-Off Keying) modulated RF signal at either **315 MHz** or **433.92 MHz** (depending on region). The signal encodes a specific 332-bit pattern at 2500 bits/second that triggers the Tesla charging port solenoid to open. The pattern is transmitted 5 times for reliability.

## Requirements

- A [HackRF One](https://greatscottgadgets.com/hackrf/one/) SDR device
- A browser with WebUSB support (Chrome / Chromium on desktop or mobile)
- For mobile: a USB OTG cable to connect the HackRF to your phone

## Usage

1. Connect your HackRF to your computer (or phone via USB OTG)
2. Open the [web app](https://xakcop.com/tesla-opener) in Chrome
3. Select the frequency for your region (315 MHz for North America, 433.92 MHz for Europe)
4. Adjust TX gain and amplifier settings as needed
5. Click **Transmit** and point the HackRF antenna at the Tesla charging port

## Project Structure

```
docs/
  index.html          # Web app UI and transmission logic
  js/hackrf.js        # WebUSB driver for HackRF (JavaScript port of libhackrf)
geniq.cpp             # C++ utility to generate IQ sample files for offline use
iq/                   # Pre-generated IQ sample files
  tesla-2M.cu8        # Unsigned 8-bit IQ samples at 2 MHz sample rate
  tesla-2M.cs8        # Signed 8-bit IQ samples at 2 MHz sample rate
  tesla-250K.cu8      # Unsigned 8-bit IQ samples at 250 KHz (rpitx compatible)
  tesla-250K.cs8      # Signed 8-bit IQ samples at 250 KHz (rpitx compatible)
```

## IQ Sample Generation

Pre-generated IQ files are included in the `iq/` directory for use with other RF tools (e.g. [rpitx](https://github.com/F5OEO/rpitx) on a Raspberry Pi). To regenerate them:

```bash
g++ -o geniq geniq.cpp
./geniq tesla
# Produces: tesla.cu8, tesla.cs8
```

## Demo with Pixel phone

The web app also works on mobile Chrome. Here is a Pixel phone with a HackRF connected via USB OTG cable:

![setup](/phone-and-hackrf.jpg)

See it in action:

[![Demo](https://img.youtube.com/vi/aOc9NCexO44/0.jpg)](https://www.youtube.com/watch?v=aOc9NCexO44)

## Credits

Credits to [@IfNotPike](https://twitter.com/IfNotPike) and [this tweet](https://twitter.com/IfNotPike/status/1507818836568858631) for the original signal research. The HackRF WebUSB driver is based on work by [cho45](https://github.com/nicot).
