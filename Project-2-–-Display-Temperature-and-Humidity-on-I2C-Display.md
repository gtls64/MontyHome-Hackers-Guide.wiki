
This project uses an I2C OLED display connected to the Raspberry Pi to show real-time temperature and humidity data from the Monty Home device.

Code : https://github.com/gtls64/MontyHome-Hackers-Guide/blob/main/sample-projects/i2c-display.py

## Components Needed
- **Raspberry Pi Zero 2**
- **SSD1306 OLED Display (128x32 or 128x64)**
- **Jumper wires**

## Wiring the OLED Display

1. **Connect the OLED display**:
   - **SCL** to **GPIO3 (SCL)**.
   - **SDA** to **GPIO2 (SDA)**.
   - **VCC** to **3.3V power**.
   - **GND** to **Ground**.

2. **Install Required Libraries**:
   - Install the OLED and BLE libraries:
     ```bash
     pip install bleak adafruit-circuitpython-ssd1306 pillow
     ```

## Code Explanation

### Full Code

```python
import asyncio
from bleak import BleakScanner, BleakClient
import board
import busio
from adafruit_ssd1306 import SSD1306_I2C
from PIL import Image, ImageDraw, ImageFont

# OLED display setup
I2C_WIDTH = 128
I2C_HEIGHT = 32
i2c = busio.I2C(board.SCL, board.SDA)
display = SSD1306_I2C(I2C_WIDTH, I2C_HEIGHT, i2c)

# Create an image for the display
image = Image.new("1", (I2C_WIDTH, I2C_HEIGHT))
draw = ImageDraw.Draw(image)
font = ImageFont.load_default()
```

### Function to Connect to Device and Display Data

```python
async def connect_and_send_queries(device):
    async with BleakClient(device.address) as client:
        print(f"Connected to {device.name} - {device.address}")

        def notification_handler(sender, data):
            response = data.decode().strip()
            if response.startswith(";RT"):
                temp_value = int(response.replace(";RT ", "")) / 100
                draw.rectangle((0, 0, I2C_WIDTH, I2C_HEIGHT), outline=0, fill=0)
                draw.text((0, 0), f"Temp: {temp_value:.2f}C", font=font, fill=255)
                display.image(image)
                display.show()
```

This function connects to the BLE device and retrieves the temperature data, which is displayed on the OLED screen.

---

