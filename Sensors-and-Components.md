### Sensors and Components i select for this project

| Component             | Purpose                                       |
|----------------------|-----------------------------------------------|
| MPU6050              | Detects motion, crash detection               |
| NEO-6M GPS Module     | Provides real-time GPS location               |
| MQ-3 Alcohol Sensor   | Detects alcohol in rider’s breath             |
| Push Button           | Manual false-alarm cancel trigger             |
| MD0508 Reed Switch    | Helmet wearing detection                      |
| Relay Module          | Disables ignition based on sensor input      |
| SIM800L GSM Module    | Sends SMS and makes calls                     |
| Buzzer & LED          | Gives audio-visual feedback                   |

### Component Comparison Table

| Component | Option 1 | Option 2 | Option 3 | Comparison Notes | **Recommended** |
|-----------|----------|----------|----------|------------------|------------------|
| **Microcontroller** | **ESP32-WROOM-32** | ESP32-S3 | Arduino Nano 33 IoT | ESP32-S3 has better AI acceleration and more GPIO; Nano 33 IoT has native BLE but weaker CPU; ESP32-WROOM-32 is well-supported, low-cost, and proven with GSM/GPS. | **ESP32-WROOM-32** |
| **Alcohol Sensor** | **MQ-3** | MQ-135 | Grove Alcohol Sensor (MPU-6050 integrated) | MQ-3 is more sensitive to ethanol; MQ-135 is multi-gas but less precise for alcohol; Grove is compact but more expensive. | **MQ-3** |
| **Crash Sensor** | **MPU-6050 (Accelerometer + Gyro)** | MPU-9250 | ADXL345 | MPU-6050 is cheap, stable, and widely supported; MPU-9250 adds magnetometer but increases cost; ADXL345 is lower power but less accurate for fast movements. | **MPU-6050** |
| **GSM Module** | **SIM800L** | SIM900 | A7670C (4G LTE) | SIM800L is compact, cheap, and supports SMS/calls; SIM900 is bigger; A7670C offers LTE but higher cost and more power use. | **SIM800L** |
| **GPS Module** | **NEO-6M** | NEO-M8N | ATGM336H | NEO-6M is proven and low-cost; NEO-M8N offers higher accuracy; ATGM336H has faster cold start but is less common. | **NEO-6M** |
| **Bluetooth** | **ESP32 Built-in BLE** | HC-05 | HM-10 | Built-in BLE avoids extra hardware; HC-05 is only Bluetooth Classic; HM-10 supports BLE but adds cost. | **ESP32 Built-in BLE** |
| **Helmet Detection Sensor** | **Reed Switch** | IR Sensor | Capacitive Touch Sensor | Reed switch is simple and robust; IR can be affected by light; capacitive touch needs fine tuning. | **Reed Switch** |
| **Power Supply** | **Li-ion 18650 + TP4056** | LiPo Battery + BMS | 12V SLA Battery | 18650 cells are cost-effective and high capacity; LiPo is lighter but more expensive; SLA is too heavy. | **Li-ion 18650 + TP4056** |

---

### Note:
- The selected components are based on **cost-effectiveness**, **availability**, and **compatibility** with the system requirements.  
- All recommended parts are widely available in electronics markets and online stores.  
- Power supply choice prioritizes **portability and safety**. 
