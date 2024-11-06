
code : https://github.com/gtls64/MontyHome-Hackers-Guide/blob/main/sample-projects/ifttt-request.py


## Objective
In this project, you’ll configure a Raspberry Pi to send a notification through IFTTT when the temperature data from the Monty Home device exceeds a specified threshold. This project uses Bluetooth Low Energy (BLE) to read temperature data from the Monty Home device and Webhooks to trigger an IFTTT Applet, enabling real-time alerts for temperature monitoring.

---

## Introduction to IFTTT and Webhooks

### What is IFTTT?
**IFTTT** (If This Then That) is a web-based automation platform that allows users to create custom workflows, known as "Applets," by connecting different applications and devices. Each Applet has:
- **Trigger**: The event that initiates the Applet (e.g., a temperature reading above a threshold).
- **Action**: The result of the trigger (e.g., sending an SMS or email notification).

### What are Webhooks?
**Webhooks** in IFTTT allow you to trigger Applets through HTTP requests. By sending an HTTP POST request to a specific Webhook URL, you can initiate an Applet from any device capable of making HTTP requests, such as a Raspberry Pi.

---

## Setting Up IFTTT Webhooks for Temperature Alerts

To use Webhooks, follow these steps to set up an IFTTT Applet that sends notifications when the Raspberry Pi detects a high temperature.

### Step 1: Create an IFTTT Account
1. Visit [IFTTT](https://ifttt.com/) and create an account if you don’t already have one.
2. After signing in, navigate to the **Explore** section.

### Step 2: Enable the Webhooks Service
1. In the IFTTT search bar, type “Webhooks” and select the **Webhooks** service.
2. Click **Connect** to enable Webhooks for your account.
3. Go to the **Webhooks documentation page** at [https://ifttt.com/maker_webhooks](https://ifttt.com/maker_webhooks) to find your unique Webhook key.

### Step 3: Create a New Applet with Webhooks
1. Go to the **My Applets** section on IFTTT.
2. Click **Create** to start a new Applet.
3. Click on **+ This** to set the trigger, search for **Webhooks**, and select **Receive a web request**.
4. Enter an **Event Name** (e.g., `temperature_alert`). Note this name, as it will be used in the Python script.
5. Click **Create Trigger**.

### Step 4: Set Up an Action for the Alert
1. After creating the trigger, click on **+ That** to define the action.
2. Choose the action you want, such as **Notifications** (IFTTT app notifications), **Email**, or **SMS**.
3. Configure the message template with placeholders like `{{Value1}}` to display temperature data in the notification.

### Step 5: Obtain Your Webhook Key and URL
1. Visit the Webhooks service page at [https://ifttt.com/maker_webhooks](https://ifttt.com/maker_webhooks) and click on **Documentation**.
2. Note the format of the Webhook URL:
   ```
   https://maker.ifttt.com/trigger/{event}/with/key/{your_IFTTT_key}
   ```
3. Replace `{event}` with your Event Name (e.g., `temperature_alert`) and `{your_IFTTT_key}` with your unique Webhook key to create your Webhook URL.

### Example URL
```plaintext
https://maker.ifttt.com/trigger/temperature_alert/with/key/your_IFTTT_key
```

---



## Customizing the IFTTT Notification

To modify the alert, change the notification template in IFTTT or adjust `TEMPERATURE_THRESHOLD` for different levels of sensitivity.

---

## Useful Links

- [IFTTT Home Page](https://ifttt.com/)
- [IFTTT Webhooks Documentation](https://ifttt.com/maker_webhooks)
- [Python Requests Library Documentation](https://docs.python-requests.org/en/master/)

With this setup, you can now monitor temperature thresholds in real time and receive notifications via IFTTT. This project is extendable for different alerts or environmental factors, making it a versatile IoT tool.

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

