
# Connecting and Sending Commands from a Raspberry Pi

We’ll use the Raspberry Pi to connect to the Monty Home device, send commands, and receive data. This section covers setting up BLE on the Pi, installing necessary libraries, and running Python scripts.

## Setting Up BLE on Raspberry Pi

1. **Confirm BLE Support**: Most modern Raspberry Pi models, including the Pi Zero 2, have built-in Bluetooth and BLE.
2. **Install Required Packages**:
   - Update your system:
     ```bash
     sudo apt-get update
     sudo apt-get upgrade
     ```
   - Install Python 3 and Pip:
     ```bash
     sudo apt-get install python3 python3-pip
     ```

## Installing Required Libraries
1. **Bleak**: A Python package for BLE communication.
   ```bash
   pip install bleak
   ```
2. **Requests** (used for IFTTT integration in Project 3):
   ```bash
   pip install requests
   ```
3. **Adafruit CircuitPython SSD1306** (used in Project 2):
   ```bash
   pip install adafruit-circuitpython-ssd1306
   ```
4. **Pillow**: A library for image manipulation, used to draw on the OLED display in Project 2.
   ```bash
   pip install pillow
   ```

## Running Python Scripts on the Raspberry Pi
Each project folder contains a Python script. Run a script by navigating to the folder and using:
   ```bash
   python3 project1_temperature_led.py
   ```

### Additional Resources
- [Python on Raspberry Pi](https://realpython.com/python-raspberry-pi/)
- [BLE on Raspberry Pi Guide](https://www.instructables.com/Control-Bluetooth-LE-Devices-From-A-Raspberry-Pi/)

---


### **BLE Commands and Queries**

| Command   | Message ID                         | Description                                                                                          |
|-----------|------------------------------------|------------------------------------------------------------------------------------------------------|
| `;QA\r\n` | `MSG_QUERY_ALL_DATA_IND`           | Returns the high and low index of all data in flash memory.                                          |
| `;QP\r\n` | `MSG_QUERY_PENDING_DATA_IND`       | Returns the high and low index of pending data in flash memory.                                      |
| `;QR\r\n` | `MSG_QUERY_RECORD`                 | Returns a record with the provided index; if the index does not exist, it will respond with a NACK.  |
| `;QM\r\n` | `MSG_QUERY_RECORD_MULTIPLE`        | Returns all records within the given indices; NACKs if none exist, otherwise sends existing records. |
| `;QS\r\n` | `MSG_QUERY_STATUS`                 | Returns the status of the device.                                                                    |
| `;QL\r\n` | `MSG_QUERY_BATTLEVEL`              | Returns the battery level as a percentage.                                                           |
| `;QT\r\n` | `MSG_QUERY_TEMP`                   | Returns the temperature reading from the NTC sensor.                                                 |
| `;QH\r\n` | `MSG_QUERY_HUMIDITY`               | Returns the relative humidity reading.                                                               |
| `;QO\r\n` | `MSG_QUERY_TVOC`                   | Returns the most recent TVOC (Total Volatile Organic Compounds) reading.                             |
| `;QC\r\n` | `MSG_QUERY_CO2`                    | Returns the most recent CO2 reading.                                                                 |
| `;QU\r\n` | `MSG_QUERY_UID`                    | Returns the unique ID of the device.                                                                 |
| `;QV\r\n` | `MSG_QUERY_VERSION`                | Returns the firmware version of the device.                                                          |
| `;QZ\r\n` | `MSG_QUERY_ZECLOCK`                | Returns the device's internal seconds timer.                                                         |
| `;CR\r\n` | `MSG_COMMAND_REBOOT`               | Reboots the device and flashes a white light.                                                        |
| `;CF\r\n` | `MSG_COMMAND_RESET`                | Performs a factory reset and reboots the device.                                                     |
| `;CS\r\n` | `MSG_COMMAND_RECORD_SYNCED`        | Marks the record with the indicated index (if it exists) with the "synced" status.                   |
| `;CM\r\n` | `MSG_COMMAND_RECORD_SYNCED_MULTIPLE` | Marks all records within the given indices as "synced"; does nothing if fewer records exist than expected. |

---
