# System Architecture

The project is divided into three main parts that work together:

- Raspberry Pi (data collection)
- WSL environment (data transfer and processing)
- Web interface (visualization)

### General Architecture

Sensors and the webcam are connected to the Raspberry Pi.  
The Raspberry Pi sends data using MQTT and also stores time-based data in InfluxDB.

MQTT messages are received in a WSL environment, where data is saved into CSV files.
These CSV files are then uploaded to Firebase.

The web dashboard reads data from Firebase and shows it in real time to the users.
Grafana is used to visualize historical data stored in InfluxDB.

### Data Flow Overview

Sensors + Webcam → Raspberry Pi → MQTT / InfluxDB  
MQTT → WSL → CSV files → Windows → Firebase → Web Dashboard  
InfluxDB → Grafana
