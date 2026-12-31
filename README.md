# IoT Health Monitoring System with Emergency Alerts

A wearable prototype that measures a patient's heart rate, blood oxygen and temperature and shows them on a live dashboard. If a reading looks wrong, a camera takes a photo of the patient and sends it to the dashboard.

Team project for the Samsung Innovation Campus IoT program (2024).

<img src="node_red/dashboard.png" width="300" alt="Dashboard with gauges for heart rate, oxygen and temperature, a photo of the patient and a Take Photo button">

## Why we built it

During COVID-19, many high-risk patients needed to be watched without someone always in the room. We wanted a simple way for a doctor or a family member to check on a patient from another place.

## How it works

```
 Sensors             ESP32               HiveMQ             Raspberry Pi
 MAX30102   ----->   reads and   ----->  MQTT     ----->    checks the readings,
 LM35                publishes           broker   <-----    takes a photo
 IMU                                       |
                                           v
                                       Node-RED
                                       dashboard
```

1. The **ESP32** reads the sensors and publishes the values over MQTT.
2. The **Raspberry Pi** listens to them. If one is outside its normal range, it takes a photo and publishes it as base64.
3. **Node-RED** shows the gauges and the photo. The **Take Photo** button asks for a photo at any time.

### When does it take a photo?

| Reading | Photo if |
|---|---|
| Heart rate | below 60 or above 100 bpm |
| Blood oxygen (SpO2) | below 95% |
| Button on the dashboard | pressed |

### MQTT topics

| Topic | From | To |
|---|---|---|
| `heart_rate`, `oxygen` | ESP32 | Raspberry Pi, Node-RED |
| `temperature` | ESP32 | Node-RED |
| `IMU_READINGS` | ESP32 | not used yet |
| `take_shot` | Node-RED | Raspberry Pi |
| `image/frame` | Raspberry Pi | Node-RED |

![Node-RED flow](node_red/flow.png)

## What's in this repository

| Folder | What it is |
|---|---|
| [`esp32/health_monitor`](esp32/health_monitor) | sensor code for the ESP32 |
| [`raspberry_pi`](raspberry_pi) | alerts and camera |
| [`node_red`](node_red) | screenshots of the dashboard and its flow |
| [`presentation_proposal`](presentation_proposal) | our presentation |
| [`early_tests`](early_tests) | small scripts from while we were building it |

## Run it

You need an MQTT broker. We used the free plan of HiveMQ Cloud.

**ESP32**
1. In `esp32/health_monitor`, copy `secrets.example.h` to `secrets.h` and fill in your WiFi and MQTT details.
2. In the Arduino IDE, install **PubSubClient** and **SparkFun MAX3010x**, then upload `health_monitor.ino`.

**Raspberry Pi** (with the camera connected)
```bash
cd raspberry_pi
cp config.example.py config.py    # then fill in your MQTT details
pip install -r requirements.txt
python camera_alerts.py
```

**Node-RED**
Rebuild the flow from the screenshots in `node_red`, and connect it to the same broker.

## Limits and next steps

- This is a student prototype, not a medical device.
- Fall detection isn't finished. The ESP32 sends a gyroscope value, while the check on the Raspberry Pi expects acceleration.
- The LM35 needs to be calibrated before its temperature can be trusted.
- The connection is encrypted, but the broker's certificate isn't checked yet.

## Team

Alaa Hamed, Helmy Ahmed, Abdulrahman Mohamed, Marwa Moniem, Abdelrahman Mahmoud and Yusuf Borham
