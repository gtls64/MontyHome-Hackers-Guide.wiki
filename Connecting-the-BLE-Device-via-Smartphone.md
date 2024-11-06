

### **Page 2: Connecting the BLE Device via Smartphone**

Using a smartphone BLE app to test BLE commands helps you familiarize yourself with sending commands and receiving data. This page will guide you through the process of scanning, connecting, and sending commands.

## 1. Install a BLE Scanner App
To communicate with the Monty Home device, download a BLE scanner app on your smartphone:
   - [nRF Connect for Mobile (iOS and Android)](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile)
   - [BLE Scanner for iOS](https://apps.apple.com/us/app/ble-scanner-4-0/id1221763603)

## 2. Connecting to the Monty Home Device
1. Open the BLE scanner app, enable Bluetooth on your phone, and tap **Scan** to find nearby BLE devices.
2. Look for the Monty Home device (typically named "MontyHome" or as specified in your configuration).
3. Once you find it, tap the device name to connect.

## 3. Sending BLE Commands
After connecting, you can send commands to retrieve specific data:
- **Navigate to Services**: In the BLE app, go to the Services or Characteristics section.
- **Write and Notify Characteristics**:
   - **Write Characteristic**: This characteristic allows you to send commands to the device.
     - **Example Command**: `;QT\r\n` to request the temperature reading.
   - **Notify Characteristic**: This characteristic shows the device’s responses.

**For a list of all commands, see the **BLE Commands and Queries** page in this wiki.**

---

