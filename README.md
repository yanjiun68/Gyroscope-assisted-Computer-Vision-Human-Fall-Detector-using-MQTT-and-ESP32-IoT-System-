# Gyroscope-Assisted Computer Vision Human Fall Detector Using MQTT and ESP32 IoT System

## Abstract

This repository presents an Internet of Things (IoT)-based human fall detection system that integrates wearable inertial sensing, computer vision, MQTT communication, and automated mobile alerting. The system is designed to reduce false fall detections by requiring synchronous confirmation from two independent sensing modalities: an MPU6050 gyroscope/accelerometer module and an ESP32-CAM visual detection unit. The ESP32-based sensor node monitors motion and posture data, while the ESP32-CAM provides image-based fall detection through a trained YOLO model. A personal computer functions as the central processing unit, receiving sensor events through MQTT, validating multi-sensor fall conditions, and issuing alerts through a Telegram bot.

The project demonstrates an end-to-end embedded and IoT safety monitoring prototype involving hardware interfacing, wireless data transmission, computer vision inference, event fusion, dashboard-ready MQTT communication, and real-time notification delivery.

---

## Repository Description

This project implements a multi-sensor fall detection architecture using:

- ESP32 Dev Kit for MPU6050 data acquisition and MQTT publishing.
- MPU6050 gyroscope and accelerometer module as a wearable neck-pendant sensor.
- ESP32-CAM for real-time visual monitoring.
- YOLO-based computer vision model for fall-related visual detection.
- MQTT protocol for communication between embedded devices and the PC host.
- PC-based processing scripts for sensor fusion and alert decision-making.
- Telegram Bot API for remote notification.
- Node-RED-compatible MQTT topics for visualisation, logging, and system monitoring.

The system only triggers a final fall alert when both the wearable inertial sensor and camera-based detection indicate a fall within a defined time window. This dual-confirmation method is intended to improve reliability compared with single-sensor fall detection systems.

---

## System Architecture

The system is composed of three main layers:

### 1. Embedded Sensing Layer

The embedded sensing layer consists of ESP32-based hardware units. The MPU6050 module is connected to an ESP32 Dev Kit and is designed to be worn as a pendant around the neck. This sensor captures body movement, orientation change, acceleration, and angular velocity. The ESP32 firmware publishes sensor readings to an MQTT broker.

The ESP32-CAM module operates as the visual sensing unit. It streams video frames over the local network, allowing the PC host to perform object detection and fall-related visual analysis.

### 2. Communication Layer

MQTT is used as the lightweight communication protocol between the sensing devices and the PC host. The implementation uses public MQTT broker settings by default and defines separate MQTT topics for raw sensor data, MPU6050 fall events, camera detection results, and camera alert events.

The MQTT-based architecture also allows external platforms such as Node-RED to subscribe to the same topics for monitoring, data visualisation, logging, and uptime observation.

### 3. Processing and Alert Layer

The PC acts as the main processing unit. It executes Python scripts that perform the following operations:

1. Subscribe to MPU6050 sensor readings.
2. Apply threshold-based motion analysis to detect possible falls.
3. Read the ESP32-CAM video stream.
4. Apply YOLO-based object detection to identify fall-related visual conditions.
5. Publish and subscribe to MQTT fall-event topics.
6. Validate whether the MPU6050 and camera detections occur within the same verification window.
7. Send a Telegram alert when both sensing sources confirm a fall.

---

## Repository Structure

```text
.
├── docs/
│   ├── architecture/
│   │   ├── block_diagram.drawio.png
│   │   └── process_diagram.drawio.png
│   └── development_artifacts/
│       └── vision_result_topic.zip
│
├── firmware/
│   ├── esp32_mpu6050_mqtt_publisher/
│   │   └── esp32_mpu6050_mqtt_publisher.ino
│   ├── ESP32_MPU6050_BUZZER_/
│   │   └── ESP32_MPU6050_BUZZER_.ino
│   ├── camera_web_server/
│   │   ├── CameraWebServer.ino
│   │   ├── app_httpd.cpp
│   │   ├── board_config.h
│   │   ├── camera_index.h
│   │   ├── camera_pins.h
│   │   └── partitions.csv
│   └── tests/
│       ├── test_esp32/
│       └── test_workingLED/
│
├── src/
│   └── pc/
│       ├── ESP32_CAM_DETECTION_PUB.py
│       ├── central_processing.py
│       ├── esp32_cam_alert_subscriber.py
│       ├── launch_all_ESP32_CAM.py
│       └── pc_mqtt_mpu6050_subscriber.py
│
├── tests/
│   ├── alerts/
│   │   ├── test_Blynk.py
│   │   ├── test_opsgenie.py
│   │   └── test_telegram.py
│   └── hardware/
│       ├── client_python.py
│       └── test_camera.py
│
├── training/
│   ├── config/
│   │   └── data.yaml
│   ├── models/
│   │   └── 1_1_2026__best.pt
│   ├── notebooks/
│   │   └── tutorial.ipynb
│   ├── results/
│   └── scripts/
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Functional Description

### MPU6050-Based Fall Detection

The MPU6050 module provides accelerometer and gyroscope readings. In the PC-side MQTT subscriber, incoming sensor data is decoded from JSON format and evaluated using threshold-based logic. The current fall condition is based on angular velocity and acceleration values:

```python
gx > GX_THRESHOLD and (ax > AX_THRESHOLD or az > AZ_THRESHOLD)
```

The implemented threshold values are:

```text
GX_THRESHOLD = 1.5
AX_THRESHOLD = 9
AZ_THRESHOLD = 9
```

When these conditions are satisfied, the system publishes an independent fall event to the MQTT topic:

```text
esp32/mpu6050/fall
```

A cooldown interval is also implemented to prevent repeated alerts from being generated continuously from the same fall event.

### ESP32-CAM and YOLO-Based Detection

The ESP32-CAM provides a real-time video stream through an HTTP stream URL. The script `ESP32_CAM_DETECTION_PUB.py` reads the stream using OpenCV and performs object detection using an Ultralytics YOLO model.

The model path is configured through the `MODEL_PATH` environment variable. By default, the repository expects the trained model to be located at:

```text
training/models/1_1_2026__best.pt
```

Detection results are converted into structured JSON messages containing object type, bounding box coordinates, confidence score, normalised centre position, and bounding box dimensions. These results are published to the MQTT topic:

```text
esp32/camera/detection
```

### Multi-Sensor Event Confirmation

The final fall decision is handled by `central_processing.py`. This script subscribes to both the MPU6050 fall event topic and the camera alert topic:

```text
esp32/mpu6050/fall
esp32/camera/alert
```

A final alert is generated only when both sensing sources report a fall within the defined verification window:

```text
VERIFICATION_WINDOW = 3 seconds
```

This design is based on sensor fusion. The inertial sensor can detect sudden posture and movement changes, while the camera can validate whether the observed body position visually corresponds to a fall. Requiring agreement between both sources reduces false positives caused by isolated sensor noise, sudden non-fall motion, camera misclassification, or environmental interference.

### Telegram Alert Notification

When a fall is confirmed, the PC host sends a Telegram message through the Telegram Bot API. The alert message includes the fall status and timestamp. Inline response buttons are also included for acknowledgement or emergency action.

Telegram credentials are not stored directly in the source code. They should be configured through environment variables using a local `.env` file.

---

## MQTT Topics

| Topic | Purpose |
|---|---|
| `esp32/mpu6050/data` | Publishes raw MPU6050 sensor readings from the ESP32 node. |
| `esp32/mpu6050/fall` | Publishes a fall event detected by MPU6050 threshold logic. |
| `esp32/camera/detection` | Publishes YOLO-based camera detection results. |
| `esp32/camera/alert` | Publishes visual fall alert events from the camera processing pipeline. |

These topics can be subscribed to by Node-RED for dashboard creation, data logging, and system uptime monitoring.

---

## Hardware Requirements

The following hardware components are used in this project:

- ESP32 Dev Kit
- ESP32-CAM module
- MPU6050 gyroscope and accelerometer module
- USB cables for programming and serial monitoring
- Computer or laptop for PC-side processing
- Wi-Fi network for ESP32 and ESP32-CAM communication
- Optional buzzer or LED module for local feedback
- Optional wearable enclosure or pendant casing for the MPU6050 unit

---

## Software Requirements

The PC-side implementation requires Python and the packages listed in `requirements.txt`.

Main Python dependencies include:

```text
opencv-python
ultralytics
paho-mqtt
requests
numpy
python-dotenv
```

The Arduino firmware requires the Arduino IDE or an equivalent ESP32 development environment. The ESP32 board package must be installed before uploading the firmware.

---

## Installation and Repository Setup

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repository-name>.git
```

### 2. Enter the Project Directory

```bash
cd <your-repository-name>
```

### 3. Pull the Latest Version

If the repository has already been cloned previously, update the local copy using:

```bash
git pull origin main
```

### 4. Create a Python Virtual Environment

```bash
python3 -m venv .venv
```

Activate the environment on Linux or macOS:

```bash
source .venv/bin/activate
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

### 5. Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Configuration

Create a local `.env` file by copying `.env.example`:

```bash
cp .env.example .env
```

Then edit `.env` and provide the required configuration values:

```env
TELEGRAM_BOT_TOKEN=PASTE_YOUR_TELEGRAM_BOT_TOKEN
TELEGRAM_CHAT_ID=PASTE_YOUR_TELEGRAM_CHAT_ID
ESP32_CAM_STREAM_URL=http://<ESP32_CAM_IP>:81/stream
MODEL_PATH=training/models/1_1_2026__best.pt
```

The `.env` file should not be uploaded to GitHub because it may contain private credentials. It should remain ignored by Git through `.gitignore`.

---

## Firmware Upload Procedure

### 1. Upload the MPU6050 MQTT Publisher Firmware

Open the following Arduino sketch:

```text
firmware/esp32_mpu6050_mqtt_publisher/esp32_mpu6050_mqtt_publisher.ino
```

Configure the Wi-Fi and MQTT settings inside the sketch if required. Then select the correct ESP32 board and upload the firmware through the Arduino IDE.

### 2. Upload the ESP32-CAM Web Server Firmware

Open the following Arduino sketch:

```text
firmware/camera_web_server/CameraWebServer.ino
```

Select the correct ESP32-CAM board configuration, provide Wi-Fi credentials, and upload the sketch. After successful upload, open the Serial Monitor to identify the assigned ESP32-CAM IP address. Use this address to update `ESP32_CAM_STREAM_URL` inside the `.env` file.

### 3. Optional Hardware Test Firmware

Test firmware is provided under:

```text
firmware/tests/
```

These sketches may be used to verify ESP32 operation, LED output, OLED functionality, or other hardware components before deploying the full fall detection system.

---

## Running the System

After the firmware has been uploaded and the `.env` file has been configured, run the full PC-side system using:

```bash
python src/pc/launch_all_ESP32_CAM.py
```

This launcher starts the main PC-side scripts:

```text
pc_mqtt_mpu6050_subscriber.py
ESP32_CAM_DETECTION_PUB.py
central_processing.py
```

To stop the system, press:

```text
Ctrl + C
```

---

## Individual Script Execution

For debugging or modular testing, each component can be executed separately.

### Run the MPU6050 MQTT Subscriber

```bash
python src/pc/pc_mqtt_mpu6050_subscriber.py
```

### Run the ESP32-CAM Detection Publisher

```bash
python src/pc/ESP32_CAM_DETECTION_PUB.py
```

### Run the Central Fall Confirmation Processor

```bash
python src/pc/central_processing.py
```

### Run the Camera Alert Subscriber

```bash
python src/pc/esp32_cam_alert_subscriber.py
```

---

## Testing Procedures

### Camera Test

```bash
python tests/hardware/test_camera.py
```

This script can be used to verify camera accessibility before running the full detection pipeline.

### Telegram Alert Test

```bash
python tests/alerts/test_telegram.py
```

This script can be used to confirm that Telegram bot credentials and chat ID settings are correct.

### Hardware Client Test

```bash
python tests/hardware/client_python.py
```

This script supports hardware communication testing during development.

---

## Node-RED Visualisation

Since MQTT is used as the communication backbone, Node-RED can be used to visualise system data by subscribing to the relevant MQTT topics. A typical Node-RED dashboard may include:

- Raw MPU6050 acceleration and gyroscope readings.
- MPU6050 fall event logs.
- ESP32-CAM detection outputs.
- Fall confirmation timestamps.
- System uptime and message activity.
- Alert history records.

This allows the prototype to support both real-time monitoring and post-event analysis.

---

## Model and Training Files

The `training/` directory contains model and training-related files, including:

- YOLO model weights.
- Dataset configuration.
- Training notebook.
- Detection performance graphs.
- Confusion matrix images.
- Supporting scripts used during the computer vision development stage.

The provided trained model is used by the PC-side camera detection script. If a new model is trained, update the `MODEL_PATH` variable in `.env`.

---

## Academic Design Rationale

The system is designed around the principle that fall detection should not depend on a single sensing modality. A wearable inertial sensor is sensitive to rapid changes in body movement and orientation, but it may generate false positives during activities such as sitting quickly, bending, shaking, or removing the device. Conversely, computer vision can observe body posture and spatial position, but it may be affected by lighting, occlusion, camera angle, and model misclassification.

By combining inertial sensing and visual detection, the system improves decision reliability through event-level verification. The PC host only triggers an emergency notification when both independent sources detect fall-related conditions within a short temporal interval. This approach forms a practical sensor-fusion mechanism suitable for a prototype-level smart healthcare or assisted-living monitoring system.

---

## Safety and Ethical Considerations

This project is intended for academic prototyping and experimental development. It should not be considered a certified medical device or a replacement for professional healthcare monitoring systems. Deployment in real environments should consider privacy, consent, camera placement, network reliability, sensor calibration, and emergency response procedures.

For privacy-sensitive environments, users should evaluate whether camera-based monitoring is appropriate and ensure that all users are informed of the system operation.

---

## Limitations

The current implementation has the following limitations:

- Fall detection thresholds may require calibration for different users.
- The ESP32-CAM detection accuracy depends on lighting, field of view, and model quality.
- MQTT communication depends on network availability and broker reliability.
- Telegram alert delivery depends on internet connectivity and valid bot credentials.
- The system is a prototype and is not clinically validated.
- The default public MQTT broker may not be suitable for production deployment.

---

## Future Improvements

Possible improvements include:

- Local MQTT broker deployment using Mosquitto.
- Improved sensor calibration and adaptive thresholds.
- More robust computer vision model training with larger datasets.
- Edge-based inference on more powerful embedded hardware.
- Database integration for long-term event storage.
- Web dashboard for real-time monitoring and report generation.
- Battery-powered wearable enclosure design.
- Encrypted communication and authentication for production use.

---

## License

This repository is prepared for academic and educational use. Add an appropriate license file before public release if the project is intended for open-source distribution.

---

## Author

Developed as an IoT and computer vision fall detection prototype integrating ESP32, MPU6050, ESP32-CAM, MQTT, Node-RED, YOLO, and Telegram alert automation.
