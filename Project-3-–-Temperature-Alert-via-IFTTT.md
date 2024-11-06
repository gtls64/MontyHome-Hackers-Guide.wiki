

This project sends an alert using IFTTT when the temperature exceeds a threshold, creating a smart notification system.

code : https://github.com/gtls64/MontyHome-Hackers-Guide/blob/main/sample-projects/ifttt-request.py

## Components Needed
- **Raspberry Pi Zero 2 with Wi-Fi**
- **IFTTT account** for creating Webhooks

## Setup and Wiring

No specific wiring is required beyond connecting the Pi to Wi-Fi. Create an IFTTT account and set up a Webhook applet to send notifications based on temperature thresholds.

## Code Explanation

### Full Code

```python
import asyncio
from bleak import BleakScanner, BleakClient
import requests

# IFTTT configuration
IFTTT_EVENT_NAME = "temperature_alert"  # Your IFTTT event name
IFTTT_KEY = "your_ifttt_key_here"       # Replace with your IFTTT key
IFTTT_URL = f"https://maker.ifttt.com/trigger/{IFTTT_EVENT_NAME}/with/key/{IFTTT_KEY}"
TEMPERATURE_THRESHOLD = 26.0
```

### Explanation:
- **IFTTT_URL**: Configures the URL for the Webhook with `IFTTT_EVENT_NAME` and `IFTTT_KEY`. Replace these with your actual IFTTT values.

### Connecting to Device and Sending Data

```python
async def connect_and_send_queries(device):
    async with BleakClient(device.address) as client:
        def notification_handler(sender, data):
            response = data.decode().strip()
            if response.startswith(";RT"):
                temp_value = int(response.replace(";RT ", "")) / 100
                print(f"Temperature: {temp_value}°C")

                # Send IFTTT request if temperature exceeds threshold
                if temp_value > TEMPERATURE_THRESHOLD:
                    response = requests.post(IFTTT_URL, json={"value1": temp_value})
                    print("Alert sent!" if response.status_code == 200 else "Failed to send alert")
```

The code checks the temperature and sends an HTTP POST request to the IFTTT Webhook if the temperature exceeds the threshold.

### Main Loop

```python
async def run_queries(device):
    while True:
        await connect_and_send_queries(device)
        await asyncio.sleep(QUERY_DELAY)
```

---

