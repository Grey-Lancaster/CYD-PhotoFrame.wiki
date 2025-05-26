# PhotoFrame Wiki

Welcome to the PhotoFrame Wiki! This guide will walk you through the setup, usage, and customization of your **CYD PhotoFrame** project.

---

## Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Features](#features)
- [Preparing Files](#preparing-files)
- [Flashing Firmware](#flashing-firmware)
- [Troubleshooting](#troubleshooting)
- [About](#about)

---

## Introduction

The **CYD PhotoFrame** is a feature-packed photo frame project designed to display images, play audio, and provide a fully customizable web interface. Built for the "Cheap Yellow Display" (CYD) ESP32 board, this project offers an affordable way to create a smart photo frame.

## Getting Started

- [Hardware Requirements](./Hardware-Requirements)
- [Software Requirements](./software-requirements)
- [Setup Instructions](./setup-instructions)

---

## Features

- **TFT Display**: 320x240 resolution, displays images and text instructions.
- **Slideshow**: Automatically cycles through photos stored on the SD card.
- **Audio Playback**: Supports `.wav` and `.mp3` files.
- **Web Interface**: Upload and manage files via a browser.
- **WiFi Configuration**: Use WiFiManager for easy setup.
- **OTA Updates**: Update firmware wirelessly using ElegantOTA.

---

# Preparing Files

### Images
- Resize images to **320x240 pixels** for optimal display.
- Save images in `.jpg` format.
- Place images on the MicroSD card or upload them via the web interface.

### Audio
- Convert audio to `.wav` or `.mp3` format using tools like [Audacity](https://www.audacityteam.org/).
- Save audio files to the MicroSD card or upload them via the web interface.

## 🛠️ Exporting `music.wav` from Audacity

To prepare a compatible `.wav` file for the CYD PhotoFrame:

1. Open or import your audio in **Audacity**.
2. Go to **File > Export > Export as WAV**.
3. In the **Export Audio** dialog, use the following settings:

   - **File name**: `music.wav`
   - **Format**: WAV (Microsoft)
   - **Channels**: Mono
   - **Sample Rate**: 44100 Hz
   - **Encoding**: Signed 16-bit PCM

4. Click **Export** to save the file.

> ✅ These settings ensure compatibility with the ESP32 audio playback library.

### 🎧 Screenshot Example

![audacity](https://github.com/user-attachments/assets/d40a5bf0-e469-4b49-89b9-d7840d2da338)
320x240 pixels**.


### Vanity Screen
- Create a custom welcome screen (`vanity.jpg`) sized to **

- Upload the file to the SPIFFS filesystem using PlatformIO.

# Flashing Firmware

### Using PlatformIO
1. Open the project in PlatformIO.
2. Connect the CYD board to your computer via USB.
3. Select the appropriate environment (CYD or CYD2) in `platformio.ini`.
4. Click "Upload" to flash the firmware.

# Troubleshooting

### Common Issues

#### Issue: No COM Port Detected
- Ensure the CH340 drivers are installed.
- Try a different USB cable or port.

#### Issue: WiFi Configuration Fails
- Double-check the ESP32 AP name and password.
- Reset the device and try again.

#### Issue: Images Don’t Display
- Ensure images are resized to **320x240 pixels**.
- Verify the SD card is formatted as FAT32.

#### Issue: Audio Doesn’t Play
- Ensure audio files are in `.wav` or `.mp3` format.
- Check the file path and SD card integrity.

For additional help, open a GitHub issue.


## About

Developed by **Grey Lancaster**. Special thanks to the open-source community for their tools and libraries that make this project possible.

