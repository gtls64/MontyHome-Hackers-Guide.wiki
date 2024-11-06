


## Objective
Use the Monty Home device’s temperature data to control an LED on the Raspberry Pi. When the temperature exceeds a specific threshold, the LED lights up as a visual alert.

Code : https://github.com/gtls64/MontyHome-Hackers-Guide/blob/main/sample-projects/turn-on-led.py

## Components Needed
- **Raspberry Pi Zero 2** (or another model with BLE support)
- **LED**
- **330-ohm resistor** (to prevent LED burnout)
- **Breadboard and jumper wires**

## Raspberry Pi Setup and Wiring

1. **Set Up the Raspberry Pi**:
   - Install **Raspberry Pi OS Lite** if you’re working headless, or **Raspberry Pi OS with Desktop** if you want a graphical interface. Follow [this guide](https://www.raspberrypi.com/software/) to install the OS onto a microSD card.
   - Configure Wi-Fi and SSH by creating `ssh` and `wpa_supplicant.conf` files on the SD card’s **boot** directory.

2. **Connect the LED**:
   - **Anode (long leg)** of the LED goes to **GPIO pin 17** on the Pi through the 330-ohm resistor.
   - **Cathode (short leg)** goes to **GND** on the Pi.
   
   Refer to [this GPIO pinout](https://pinout.xyz/) for specific pin locations.

## Code Explanation

### Full Code

```python
import asyncio
from bleak import BleakScanner, BleakClient
import RPi.GPIO as GPIO

# Configuration variables
DEVICE_NAME = "YourDeviceName"  # BLE device name
TEMPERATURE_THRESHOLD = 26.0  # Temperature threshold in Celsius
LED_PIN = 17  # GPIO pin for LED connection
QUERY_DELAY = 30  # Delay in seconds between each query
```

- **DEVICE_NAME**: Set this to the name of your Monty Home BLE device.
- **TEMPERATURE_THRESHOLD**: Temperature value that will turn on the LED when exceeded.
- **LED_PIN**: Specifies the GPIO pin connected to the LED.
- **QUERY_DELAY**: Interval between each BLE query in seconds.

### GPIO Setup for LED

```python
# GPIO setup for the LED
GPIO.setmode(GPIO.BCM)  # Set GPIO numbering mode
GPIO.setup(LED_PIN, GPIO.OUT)  # Set LED pin as an output
```

### Scanning for BLE Device

```python
async def find_device_by_name():
    print(f"Searching for BLE device named '{DEVICE_NAME}'...")
    devices = await BleakScanner.discover()

    for device in devices:
        if device.name == DEVICE_NAME:
            print(f"Device found: {device.name} - {device.address}")
            return device
    print("Device not found.")
    return None
```

This function scans for nearby BLE devices, looking for one matching `DEVICE_NAME`.

### Connecting and Sending Commands

```python
async def connect_and_send_queries(device):
    async with BleakClient(device.address) as client:
        print(f"Connected to {device.name} - {device.address}")

        def notification_handler(sender, data):
            response = data.decode().strip()
            if response.startswith(";RT"):
                temp_value = int(response.replace(";RT ", "")) / 100
                print(f"Current Temperature: {temp_value}°C")

                # LED control based on temperature threshold
                if temp_value > TEMPERATURE_THRESHOLD:
                    GPIO.output(LED_PIN, GPIO.HIGH)  # Turn LED on
                    print(f"LED ON - Temperature exceeds {TEMPERATURE_THRESHOLD}°C")
                else:
                    GPIO.output(LED_PIN, GPIO.LOW)  # Turn LED off
                    print(f"LED OFF - Temperature is below {TEMPERATURE_THRESHOLD}°C")

        await client.start_notify(notify_characteristic, notification_handler)
        await asyncio.sleep(QUERY_DELAY)  # Wait for notification
        await client.stop_notify(notify_characteristic)
```

The **notification_handler** receives BLE notifications and updates the LED based on the temperature threshold.

### Main Loop

```python
async def run_queries(device):
    while True:
        await connect_and_send_queries(device)
        await asyncio.sleep(QUERY_DELAY)
```

---

 potential of BLE, GPIO, I2C, and IoT. Enjoy exploring and expanding!