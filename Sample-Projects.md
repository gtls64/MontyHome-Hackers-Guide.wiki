
### **Page 4: Project 1 – Temperature-Based LED Control**

## Objective
Control an LED based on the temperature data received from the Monty Home device.

Code : 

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

---

