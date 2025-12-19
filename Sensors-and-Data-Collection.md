# Sensors and Data Collection

The Raspberry Pi is responsible for collecting all physical data from the system.

### Sensors Used

- Ultrasonic sensor: measures how full the trash bin is
- Gas sensor: checks gas levels inside the trash bin
- Moisture sensor: monitors soil humidity in plants
- Button: allows user interaction to gain points
- RFID reader: identifies users with RFID cards
- Webcam: detects user activity during recycling

Each sensor has its own script or logic inside the main program. All sensor readings
are saved locally into CSV files as a backup.

The webcam uses basic computer vision to detect activity related to recycling actions.
