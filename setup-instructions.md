# Setup Instructions

This guide will walk you through setting up your **CYD PhotoFrame** from start to finish, including preparing the hardware, uploading the firmware, and configuring the device.

---

## 1. Prepare Your Hardware

1. **Verify Components**:
   - Ensure you have all the required hardware from the [Hardware Requirements](./Hardware-Requirements) page.
   - Insert the MicroSD card into the CYD board's SD card slot.

2. **Power Your Device**:
   - Connect the CYD board to your computer using a USB cable.

---

## 2. Install Necessary Software

### PlatformIO Installation
1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Install the [PlatformIO IDE extension](https://platformio.org/install/ide?install=vscode).

### CH340 Driver Installation
1. If your computer does not recognize the CYD board, download and install the CH340 driver:
   - [Windows Driver](https://sparks.gogo.co.nz/assets/_site_/downloads/CH34x_Install_Windows_v3_4.zip)
   - [Mac OS Driver](https://sparks.gogo.co.nz/assets/_site_/downloads/CH34x_Install_Mac_v1.5.zip)

---

## 3. Flash the Firmware

### Using PlatformIO
1. Open the project in Visual Studio Code.
2. Connect the CYD board to your computer via USB.
3. In the `platformio.ini` file, select the appropriate environment:
   - `env:CYD` for boards with one USB port.
   - `env:CYD2` for boards with two USB ports.
4. Click the **Upload** button in the PlatformIO toolbar.

### Using Precompiled `.bin` File
1. Download the latest `.bin` file from the [Releases](https://github.com/your-repository/releases) page.
2. Use the [ESP32 Flash Download Tool](https://www.espressif.com/en/support/download/other-tools) to flash the `.bin` file:
   - Bootloader: `0x1000`
   - Partition Table: `0x8000`
   - Application: `0x10000`
3. Click **Start** to flash.

---

## 4. Configure WiFi

If the CYD PhotoFrame does not connect to WiFi:
1. The board will create an access point named `ESP32_AP`.
2. Connect to the access point using your computer or phone.
3. Open a browser and go to `192.168.4.1`.
4. Follow the on-screen instructions to configure your WiFi.

---

## 5. Upload Files

### Upload Images to the SD Card
1. Resize your images to **320x240 pixels**.
2. Save them in `.jpg` format.
3. Copy the images to the root directory of your SD card.

### Upload Vanity Screen
1. Place your custom `vanity.jpg` (320x240 pixels) in the `data` folder of your project.
2. Use PlatformIO to upload the filesystem:
   - Open the PlatformIO menu.
   - Select **Build Filesystem Image**.
   - Select **Upload Filesystem Image**.

---

## 6. Start the Frame

1. Once the firmware is flashed and files are uploaded, restart the CYD board.
2. The device will display the vanity screen and start the slideshow automatically.

---

## Next Steps

- Learn how to use the [Web Interface](./Web-Interface) to upload files and manage settings.
- Troubleshoot any issues on the [Troubleshooting](./Troubleshooting) page.
