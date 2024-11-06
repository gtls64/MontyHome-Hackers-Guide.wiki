
## Objective
Display real-time temperature and humidity readings on an I2C OLED screen connected to the Raspberry Pi.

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

---


