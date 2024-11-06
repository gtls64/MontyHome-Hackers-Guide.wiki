
### **Page 1: Introduction**

# Welcome to the MontyHome-Hackers-Guide

Welcome to the **Monty Home Device Hacking Guide**! This guide is designed to take you through everything you need to know to connect to, control, and extend the functionality of the Monty Home BLE device. This BLE device was initially created to monitor compost conditions, but we will use it to demonstrate different projects to show its potential for other applications.

#### **What You’ll Learn**
- **Basics of Bluetooth Low Energy (BLE)**: A technology commonly used in IoT and wearable devices.
- **Raspberry Pi Setup and Configuration**: Learn how to set up a Raspberry Pi for BLE and I2C communication.
- **Three Sample Projects**:
   - **Project 1**: Use temperature data from the device to control an LED.
   - **Project 2**: Display temperature and humidity on an I2C OLED display.
   - **Project 3**: Send a notification alert through IFTTT when a temperature threshold is exceeded.

#### **Who is this Guide For?**
This guide is perfect for beginners who have a Raspberry Pi and want to learn about BLE communication and hardware interaction. No prior experience with BLE or Raspberry Pi is necessary; each section is detailed to ensure success.

---

## What is Bluetooth Low Energy (BLE)?

### Overview of BLE
Bluetooth Low Energy (BLE) is a wireless communication technology optimized for low power consumption, which makes it ideal for devices that need to operate on a small battery for a long time. BLE is used in many Internet of Things (IoT) devices, such as fitness trackers, smartwatches, and environmental sensors.

### Key Concepts in BLE


**Services and Characteristics**: Data on BLE devices is organized into **services** (categories of data) and **characteristics** (individual pieces of data within each category).
   - **Example**: A “Temperature Service” might have a “Temperature Characteristic” that reports the temperature.

### Additional Resources on BLE
- [Bluetooth Low Energy Explained](https://novelbits.io/bluetooth-low-energy-ble-complete-guide/) – A beginner’s overview of BLE.
- [Adafruit BLE Learning Guide](https://learn.adafruit.com/introduction-to-bluetooth-low-energy/introduction) – Practical BLE guide from Adafruit.

---

Here's an expanded section to cover setting up a Raspberry Pi with a desktop environment in addition to the headless setup option. This way, users have guidance whether they prefer a GUI or command-line interface.

---

## Getting Started with the Raspberry Pi

The Raspberry Pi Zero 2 is a small, affordable computer that supports BLE, making it a perfect device for communicating with BLE devices. Here’s how to set up your Pi for this guide.

### Raspberry Pi Setup Options

You can set up your Raspberry Pi in either **headless mode** (without a monitor, keyboard, or mouse) or with a **desktop environment**. Follow the steps below for either setup.

### Option 1: Headless Operation (No Desktop Environment)
Headless setup is ideal if you prefer to access your Pi remotely via SSH.

1. **Download Raspberry Pi Imager**: You can download the Raspberry Pi Imager from [here](https://www.raspberrypi.com/software/). This tool allows you to easily write the Raspberry Pi operating system (OS) to a microSD card.
2. **Install Raspberry Pi OS Lite**: Insert your microSD card into your computer, open Raspberry Pi Imager, and select **Raspberry Pi OS Lite** (without desktop). This lightweight version is ideal for headless use, where you’ll operate the Pi entirely through the command line.
3. **Configure SSH and Wi-Fi**:
   - Create an empty file named `ssh` (no file extension) in the root of the microSD card's **boot** directory to enable SSH.
   - Create a `wpa_supplicant.conf` file in the **boot** directory with the following content to set up Wi-Fi:
     ```plaintext
     country=US
     ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
     update_config=1

     network={
         ssid="YourNetworkSSID"
         psk="YourNetworkPassword"
     }
     ```
   - Replace `"YourNetworkSSID"` and `"YourNetworkPassword"` with your Wi-Fi details. The country code should also match your location (e.g., `US` for the United States).

### Option 2: Desktop Environment Setup
If you prefer to use a graphical interface, you can set up your Pi with a desktop environment, allowing you to connect a monitor, keyboard, and mouse directly to the Pi.

1. **Install Raspberry Pi OS with Desktop**:
   - Use Raspberry Pi Imager as above but select **Raspberry Pi OS (with desktop)** for a full GUI experience.
   - Write the OS to the microSD card and insert it into your Pi.

2. **Initial Configuration**:
   - Connect a monitor, keyboard, and mouse to the Pi.
   - Boot up the Pi and complete the setup wizard, including selecting your country, language, and time zone.
   - Connect to Wi-Fi through the desktop interface or via Ethernet if available.
   - Open **Terminal** to update your system:
     ```bash
     sudo apt update
     sudo apt upgrade
     ```

3. **Enable Bluetooth**:
   - Open **Raspberry Pi Configuration** from the Preferences menu and enable Bluetooth if it's not enabled by default.

4. **Set Up VNC (Optional)**:
   - If you want to access the desktop environment remotely, enable **VNC** from the Raspberry Pi Configuration settings. This allows you to view the desktop remotely on another computer or mobile device.
   - Install VNC Viewer on your device and connect to your Pi using its IP address.

### Helpful Links for Setup
- [Setting Up a Headless Raspberry Pi](https://www.raspberrypi.org/documentation/computers/configuration.html#setting-up-a-headless-raspberry-pi)
- [Setting Up a Raspberry Pi with Desktop](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up) – Full setup guide with desktop environment.
- [Raspberry Pi GPIO Pin Guide](https://pinout.xyz/) – A detailed guide to Raspberry Pi pins.

--- 

