# Web Interface

The **Web Interface** for the CYD PhotoFrame allows you to easily manage and customize your device directly from a browser. This guide explains how to access and use the interface.

---

## Accessing the Web Interface

1. **Find the Device's IP Address**:
   - Once the CYD PhotoFrame connects to your WiFi, it will display the IP address on the screen.
   - Alternatively, if you’ve enabled mDNS, you can access the device at `http://photoframe.local` (depending on your network configuration).

2. **Open the Interface**:
   - Enter the IP address (e.g., `http://192.168.1.100`) or `http://photoframe.local` into your browser.

---

## Features

The Web Interface provides the following functionality:

### 1. **Upload Files**
   - **Images**: Upload `.jpg` files to be displayed in the slideshow.
   - **Audio**: Upload `.mp3` or `.wav` files for playback.
   - Files will be saved to the SD card or internal storage, depending on the configuration.

### 2. **Slideshow Settings**
   - Adjust the slideshow speed (e.g., delay between images).
   - Configure the transition effect (if supported).

### 3. **Firmware Updates**
   - Use the [ElegantOTA](https://github.com/ayushsharma82/ElegantOTA) feature to upload new firmware (if enabled).

---

## How to Use the Upload Function

1. Navigate to the **Upload Files** section.
2. Click **Choose File** and select an image or audio file from your computer.
3. Click **Upload** to transfer the file to the CYD PhotoFrame.
4. Once uploaded, the file will be automatically added to the slideshow or audio playlist.

---

## Troubleshooting

### Unable to Connect to the Web Interface
- Ensure the CYD PhotoFrame is connected to your WiFi network.
- Verify the IP address displayed on the screen matches what you're entering in the browser.

### Upload Errors
- Check the file format:
  - Images must be `.jpg` and sized to **320x240 pixels**.
  - Audio must be `.mp3` or `.wav`.
- Ensure the SD card has enough free space.

---

## Next Steps

Learn more about [Setting Up the PhotoFrame](./Setup-Instructions) or refer to the [Troubleshooting Guide](./Troubleshooting) for additional help.
