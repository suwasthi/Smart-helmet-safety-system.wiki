# How It Works

1. Sensors monitor alcohol level, helmet status, and detect crashes.
2. If alcohol is detected, the ESP32 disables the vehicle ignition.
3. If a crash is detected:
   - The GPS module gets location data.
   - The ESP32 sends location to the mobile app via Bluetooth.
   - The mobile app finds the nearest hospital and returns the number.
   - The SIM800L GSM module automatically calls the hospital and optionally sends an SMS alert to a family member.

Block Diagram:

<img width="786" height="481" alt="image" src="https://github.com/user-attachments/assets/9662f80e-7245-4ffc-ac18-00b8929e92a1" />

Architecture Diagram:

<img width="1200" height="512" alt="image" src="https://github.com/user-attachments/assets/3150806a-8809-4801-b5ab-fcf5d68483b1" />


