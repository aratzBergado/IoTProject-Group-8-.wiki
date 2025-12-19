# Data Storage

The project uses multiple storage systems to ensure data safety and flexibility.

### CSV Files

Local CSV files are used as backups:
- Sensor readings
- User data
- Point history

These files allow the system to keep data even if there are connection problems.

### Firebase

Firebase stores structured data that is easy to read from the website.
Each type of data has its own collection, such as users, sensors, events and leaderboard.

### InfluxDB

InfluxDB is used to store time-based data.
It allows historical analysis and is mainly used together with Grafana.
