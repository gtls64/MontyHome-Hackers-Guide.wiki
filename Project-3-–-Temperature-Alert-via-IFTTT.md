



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

--- 
