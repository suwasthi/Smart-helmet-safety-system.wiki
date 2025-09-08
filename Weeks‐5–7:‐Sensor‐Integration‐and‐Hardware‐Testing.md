### Tasks Completed
- **Alcohol sensor integration:**
  - Connected MQ3 sensor to ESP32 ADC pins.
  - Calibrated sensor for baseline ethanol detection.
  - Verified readings via Serial Monitor.
- **Crash detection sensor integration:**
  - Connected MPU6050 via I²C (SDA/SCL).
  - Calibrated offsets for X, Y, Z axes.
  - Tested Mag values for walking, running, and soft/hard impacts.
- **Data transfer validation:**
  - Verified ESP32 reads sensor values correctly.
  - Confirmed BLE communication to mobile app.

### Validation Summary

| Test Scenario | Expected Result | Observed Result | Status |
|---------------|----------------|----------------|--------|
| Helmet still  | No crash       | No crash       | ✅ Pass |
| Gentle shake  | No crash       | No crash       | ✅ Pass |
| Soft drop     | No crash       | No crash       | ✅ Pass |
| Hard drop     | Crash detected | Crash detected | 🔄 In Progress |
| Run/Walk      | No crash       | No crash       | ✅ Pass |

### Notes
- Breadboard setup unstable for testing.
- Jumper wires need securing for higher-impact tests.

<img src="https://github.com/user-attachments/assets/c70c3ce3-fcf4-4fa7-be39-a010569d6a66" alt="Helmet" width="300"/>
