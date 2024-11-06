Here’s the complete guide in Markdown format for easy copying into your GitHub wiki.

---

### Page 1: Introduction

# Welcome to the MontyHome-Hackers-Guide

Welcome to the **Monty Home Device Hacking Guide**! This guide provides everything you need to know to extend the capabilities of the Monty Home BLE device. This guide assumes you have a Raspberry Pi Zero 2 and a basic understanding of Python, but it will cover key concepts in Bluetooth Low Energy (BLE), Raspberry Pi setup, and connecting external hardware.

---

## What is Bluetooth Low Energy (BLE)?
Bluetooth Low Energy (BLE) is a wireless communication technology optimized for low power consumption, making it ideal for IoT devices that need to run on small batteries. Unlike traditional Bluetooth, BLE transmits data in small bursts instead of continuous streaming, conserving energy while still allowing devices to communicate.

### Key Concepts of BLE
1. **GATT (Generic Attribute Profile)**: BLE devices use the GATT profile to structure data exchange between devices. Each device can be either a **GATT server** (stores data) or **GATT client** (requests data).
2. **Services and Characteristics**: BLE data is organized into **services** (groups of related data) and **characteristics** (individual data points).

### Additional Resources on BLE
- [Bluetooth Low Energy Explained](https://www.novelbits.io/bluetooth-low-energy-introduction/)
- [Adafruit BLE Learning Guide](https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend/ble-basics)

---

## Getting Started with the Raspberry Pi

The Raspberry Pi Zero 2 is a small, affordable computer that can run a Linux-based operating system, connect to external devices, and support BLE communication. We’ll use it as our central hub for connecting to the Monty Home device.

### Raspberry Pi Setup Steps
1. **Download Raspberry Pi Imager**: [Raspberry Pi Imager](https://www.raspberrypi.com/software/) makes it easy to install the OS on your microSD card.
2. **Install Raspberry Pi OS**: Use Raspberry Pi OS Lite if you don’t need a desktop environment.
3. **Enable Headless Operation**: If you’re not connecting a monitor, create an empty file named `ssh` and a `wpa_supplicant.conf` file on the SD card’s boot directory to enable SSH and Wi-Fi.

### Helpful Links for Setup
- [Setting Up a Headless Raspberry Pi](https://www.raspberrypi.org/documentation/computers/configuration.html#setting-up-a-headless-raspberry-pi)
- [Raspberry Pi GPIO Pin Guide](https://pinout.xyz/)

---

### Page 2: Connecting the BLE Device via Smartphone

Using a smartphone BLE app allows you to test BLE commands easily. This page will guide you through scanning, connecting, and sending commands.

## 1. Install a BLE Scanner App
Download a BLE scanner app on your smartphone to discover and connect to the Monty Home device:
   - [nRF Connect for Mobile (iOS and Android)](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile)
   - [BLE Scanner for iOS](https://apps.apple.com/us/app/ble-scanner-4-0/id1221763603)

## 2. Scanning for the Monty Home Device
1. Open the app, enable Bluetooth, and tap **Scan**.
2. Look for the device with the name "MontyHome" or the device name specified in your configuration.
3. Tap the device to connect.

## 3. Sending and Receiving Commands
After connecting, navigate to the **Services** or **Characteristics** section:
- **Write Characteristic**: Enter and send commands to request data, such as temperature and humidity.
  - Example command for temperature: `;QT\r\n`
- **Notify Characteristic**: Read responses from the device here.

### BLE Command Reference
For a list of commands, see the **BLE Commands and Queries** page in this wiki.

---

### Page 3: Connecting and Sending Commands from a Raspberry Pi

In this section, we’ll guide you through setting up BLE on your Raspberry Pi, installing the necessary libraries, and running Python scripts to interact with the Monty Home device.

## Setting Up BLE on Raspberry Pi

1. **Check BLE Support**: Ensure your Pi supports BLE. Most modern Raspberry Pi models, including the Pi Zero 2, have built-in Bluetooth.
2. **Install Required Packages**:
   - Update your system:
     ```bash
     sudo apt-get update
     sudo apt-get upgrade
     ```
   - Install Python 3 and Pip if not already installed:
     ```bash
     sudo apt-get install python3 python3-pip
     ```

## Installing Required Libraries
1. **Bleak**: For Bluetooth communication.
   ```bash
   pip install bleak
   ```
2. **Requests** (needed for Project 3):
   ```bash
   pip install requests
   ```
3. **Adafruit CircuitPython SSD1306** (for Project 2):
   ```bash
   pip install adafruit-circuitpython-ssd1306
   ```
4. **Pillow** (for image manipulation):
   ```bash
   pip install pillow
   ```

## Running Python Scripts on the Raspberry Pi
Each project folder contains a Python script to scan, connect, and send BLE commands. For example, run **Project 1** with:
   ```bash
   python3 project1_temperature_led.py
   ```

### Additional Resources
- [Python on Raspberry Pi](https://www.raspberrypi.org/documentation/computers/python.html)
- [Getting Started with Python BLE on Raspberry Pi](https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/ble_bluetooth)

---

### Page 4: Project 1 – Temperature-Based LED Control

## Objective
Control an LED based on the temperature data received from the Monty Home device.

## Components Needed
- **Raspberry Pi Zero 2**
- **LED and 330-ohm resistor**
- **Breadboard and jumper wires**

## Hardware Setup
1. Place the LED on the breadboard.
2. Connect the anode (longer leg) of the LED to **GPIO pin 17** through a resistor.
3. Connect the cathode (shorter leg) to a ground (GND) pin.

## Code Explanation
- **Query for Temperature**: The script sends `;QT\r\n` to request the temperature.
- **LED Control**: If the temperature exceeds a threshold, the LED lights up.

## Running the Code
1. Set your desired threshold in `TEMPERATURE_THRESHOLD`.
2. Run the script:
   ```bash
   python3 project1_temperature_led.py
   ```

### Resources and Further Reading
- [Controlling GPIO Pins with Python](https://www.raspberrypi.org/documentation/usage/gpio/python/README.md)
- [How to Use LEDs with Raspberry Pi](https://www.circuitbasics.com/raspberry-pi-gpio-basics-how-to-control-an-led/)

---

### Page 5: Project 2 – Display Temperature and Humidity on I2C Display

## Objective
Use an OLED I2C display to show real-time temperature and humidity data.

## Components Needed
- **Raspberry Pi Zero 2**
- **SSD1306 OLED Display (128x32 or 128x64)**
- **Jumper wires**

## Hardware Setup
1. Connect the OLED display:
   - **SCL** to GPIO3.
   - **SDA** to GPIO2.
   - **VCC** to 3.3V power.
   - **GND** to ground.

## Code Explanation
- **BLE Queries**: Queries `;QT\r\n` for temperature and `;QH\r\n` for humidity.
- **Display Update**: Uses Pillow to render text on the OLED display, showing temperature and humidity.

## Running the Code
   ```bash
   python3 project2_display.py
   ```

### Additional Resources
- [Guide to Using OLED with Raspberry Pi](https://learn.adafruit.com/monochrome-oled-breakouts/python-usage)
- [Pillow Documentation](https://pillow.readthedocs.io/en/stable/)

---

### Page 6: Project 3 – Temperature Alert via IFTTT

## Objective
Send an IFTTT alert when the temperature exceeds a specified threshold.

## IFTTT Overview
IFTTT (If This Then That) is a free web-based service to create chains of simple conditional statements. In this project, we’ll use IFTTT’s Webhooks service to send an alert when the temperature from the Monty Home device is too high.

## Setting Up IFTTT
1. Sign up for an account at [IFTTT](https://ifttt.com/).
2. Create a new **Applet** with a Webhook trigger:
   - Choose **Webhooks** as the “If” trigger.
   - Set up a new event name (e.g., `temperature_alert`).
3. Copy your Webhooks **API Key** from the IFTTT settings.

## Code Explanation
- **Temperature Query**: Uses `;QT\r\n` to get temperature data.
- **IFTTT Webhook**: Sends a POST request to IFTTT if the temperature exceeds the threshold.

## Running the Code
1. Replace `IFTTT_EVENT_NAME` and `IFTTT_KEY` in the script with your values.
2. Run the script:
   ```bash
   python3 project3_ifttt_alert.py
   ```

### Resources
- [IFTTT Web

hooks Documentation](https://ifttt.com/maker_webhooks)
- [Setting Up Webhooks in IFTTT](https://medium.com/@shantanusinha/how-to-use-webhooks-in-ifttt-d559afdfd642)

---

Each section is organized to give newcomers a step-by-step guide, complete with setup details, external resources, and clear explanations for each part of the project. This structure should work well for your GitHub wiki.