# Communication

The project uses different communication methods to move data between systems.

### MQTT

- Mosquitto broker is used
- Raspberry Pi publishes sensor data
- WSL subscribes to MQTT topics
- Messages are received and saved into CSV files

MQTT allows real-time communication between different computers and operating systems.

### Firebase

Firebase Realtime Database is used to store live data for the web dashboard.

- Sensor data
- User information
- Events and points
- Leaderboard data

Python scripts read CSV files and upload the data automatically to Firebase whenever
the files change.
