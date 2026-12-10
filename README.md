# IoT-Based Real-Time Energy Monitoring System

An IoT-based energy monitoring system developed as a midterm project for **CSE407 – Green Computing** at East West University (Summer 2025).

The project uses a **Tuya-compatible Smart Plug** to monitor the real-time electricity consumption of a physical refrigerator. It collects voltage, current, and energy consumption data through the Tuya Cloud API, stores the readings in MongoDB, and visualizes them through a web-based dashboard.

The system also includes remote ON/OFF control of the connected appliance.

## Project Overview

The system connects physical hardware with cloud-based data processing and web visualization.

**How It Works:**

1. A Tuya Smart Plug is physically connected to a refrigerator.
2. The plug collects electricity consumption data.
3. Data is retrieved through the Tuya Cloud API.
4. A Node.js and Express backend processes the readings.
5. Energy data is stored in MongoDB Atlas.
6. The web dashboard displays real-time measurements and graphical visualizations using Chart.js.

## Key Features

- Real-time electricity monitoring.
- Voltage, current, and energy consumption tracking.
- Interactive energy consumption graphs.
- Historical energy data visualization.
- Remote ON/OFF appliance control.
- Cloud-based data collection and storage.
- Responsive web dashboard.

## Technologies Used

| Component | Technologies |
|---|---|
| Hardware | Tuya Wi-Fi Smart Plug |
| IoT Platform | Tuya IoT Cloud API |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Frontend | HTML, CSS, JavaScript |
| Visualization | Chart.js |
| Deployment | Vercel / Cloud Hosting |

## Project Repositories

This project uses two separate GitHub repositories for its web interface and backend functionality.

### 1. Frontend – Tuya Web Dashboard

[**tuya-web Repository**](https://github.com/sanjana514/tuya-web)

Contains the web-based energy monitoring dashboard, including data visualization, monitoring interface, and appliance control functionality.

### 2. Backend – Tuya Backend

[**tuya-backend Repository**](https://github.com/sanjana514/tuya-backend)

Contains the backend implementation responsible for communicating with the Tuya Cloud API, collecting energy readings, processing requests, and storing data in MongoDB.

## Live Dashboard

**Dashboard:** https://tuya-web.vercel.app/

The dashboard is publicly deployed. However, displaying live readings requires the physical Tuya Smart Plug to be connected to the refrigerator or another supported electrical appliance, along with the configured backend and Tuya Cloud connection.

**Note:** Since the physical hardware is not currently connected, live energy readings and appliance control may not be available when visiting the deployed dashboard.

Dashboard screenshots, historical graphs, hardware setup, and data collection evidence are available in the original project report.

## Project Information

- **Course:** CSE407 – Green Computing
- **Institution:** East West University
- **Department:** Computer Science and Engineering
- **Semester:** Summer 2025
- **Project Type:** Individual Midterm Project
- **Project Focus:** IoT, Smart Energy Monitoring, Cloud Computing, and Data Visualization

## Future Improvements

- Support for multiple smart appliances.
- Machine learning-based energy consumption prediction.
- Automated energy budgeting and consumption alerts.
- Extended historical analytics and reporting.

---

**Developed by Sanjana Kazi Supti**

B.Sc. in Computer Science and Engineering  
East West University
