# Smart Water Level Management - IoT Project

## 1. Project Summary
This project implements an IoT system that monitors water tank level and applies safety actions in real time.

Main goals:
- Measure distance with an ultrasonic sensor (HC-SR04 via ESP32 simulation)
- Convert distance to fill percentage
- Trigger automatic safety logic when critical threshold is reached
- Persist measurement history
- Display system state in a dashboard
- Prepare notification integration via WhatsApp gateway

The middleware logic for Member 3 is fully implemented in this repository with an import-ready Node-RED flow.

## 2. Team Roles
- Member 1: Embedded logic and documentation
- Member 2: WiFi and MQTT connectivity
- Member 3: Middleware and application logic (this repo implementation focus)
- Member 4: UI dashboard and end-user interaction

## 3. Implemented Scope (Member 3)
This repository includes all requested Member 3 tasks:
- MQTT broker setup with HiveMQ
- Node-RED flow orchestration
  - MQTT In -> Function -> Switch
- Data intelligence
  - Conversion from distance (cm) to fill percentage
- Data storage
  - Appending timestamped records to a JSON history file
- Exportable Node-RED flow JSON file for report annex

## 4. Repository Structure
- rapport-projet-IoT.pdf
  - Original project report
- rapport-projet-IoT.txt
  - Extracted report text
- member3-node-red-flow.json
  - Importable Node-RED flow export
- historique_eau.json
  - Local history storage (JSON lines)
- MEMBRE3-EXECUTION.md
  - Focused execution quick guide
- README.md
  - This full project documentation

## 5. Architecture Overview
Layered design:
- Perception layer
  - ESP32 + HC-SR04 + servo in simulation
- Network layer
  - WiFi + MQTT transport
- Middleware layer (Node-RED, Member 3)
  - MQTT receive, conversion, threshold routing, storage, alert route
- Application layer
  - Dashboard widgets (gauge and trend chart)

### Data flow
1. Device publishes distance in cm to MQTT topic: iot/water/distance
2. Node-RED receives the payload
3. Function node converts distance to fill percentage using tank height 30 cm
4. Switch node splits processing:
   - >= 90%: critical branch (alert path)
   - < 90%: normal branch
5. Every processed value is persisted with timestamp in historique_eau.json
6. Fill percentage is forwarded to dashboard gauge and chart

## 6. Formula and Logic
Conversion rule:
fill_percent = ((30 - distance_cm) / 30) * 100

Bounding and safety:
- Values are clamped to range [0, 100]
- Final value is rounded to nearest integer
- Threshold for critical state is 90%

## 7. Prerequisites
Install these tools:
- Node.js (already available)
- Node-RED
- Node-RED Dashboard package

Quick checks:
- node --version
- node-red --version

If dashboard nodes are missing, install in Node-RED editor:
- Menu -> Manage palette -> Install -> node-red-dashboard

## 8. How To Run
### Step 1: Start Node-RED
Run:

```powershell
node-red
```

### Step 2: Open editor
In browser:
- http://127.0.0.1:1880

### Step 3: Import flow
- Menu -> Import
- Select file: member3-node-red-flow.json
- Deploy

### Step 4: Verify dashboard
Open:
- http://127.0.0.1:1880/ui

## 9. MQTT Test Procedure
Publish sample messages to topic iot/water/distance.

Possible methods:
- Any MQTT client (MQTTX, mosquitto_pub, Node-RED inject+mqtt out)
- Payload must be numeric distance in cm

Examples and expected behavior:
- Payload 3
  - Fill is around 90% or more
  - Critical branch should trigger
  - Record appended to historique_eau.json
- Payload 20
  - Fill is around 33%
  - Normal branch path
  - Record appended to historique_eau.json

## 10. WhatsApp Alert Integration
The flow includes a CallMeBot HTTP request branch with placeholders.

In function node Build Critical Alert, replace:
- {{PHONE}} with your WhatsApp phone format required by CallMeBot
- {{API_KEY}} with your API key

After replacement and deploy:
- Critical values (>= 90%) trigger HTTP request alert

Note:
- If placeholders are not replaced, alert request is only structural/demo.

## 11. Storage Format
historique_eau.json uses JSON lines, one object per line.

Record fields:
- timestamp
- distance_cm
- fill_percent

Sample line:

```json
{"timestamp":"2026-03-29T15:20:00.000Z","distance_cm":12,"fill_percent":60}
```

## 12. Deliverables Checklist (Member 3)
- Flow screenshot from Node-RED editor after deploy
- Export JSON file
  - member3-node-red-flow.json
- Evidence of middleware logic
  - Conversion and threshold nodes
- Evidence of data persistence
  - historique_eau.json entries

## 13. Troubleshooting
### Flow does not import
- Validate JSON format
- Ensure full file content copied/imported
- Use latest Node-RED version

### Dashboard nodes missing
- Install node-red-dashboard from palette manager
- Redeploy flow

### No data shown in gauge/chart
- Confirm messages are published to exact topic iot/water/distance
- Confirm payload is numeric
- Check debug sidebar for invalid payload warnings

### File not updating
- Verify Node-RED process has permission to write project directory
- Confirm file node path points to ./historique_eau.json

### Alert not sent
- Replace CallMeBot placeholders
- Check HTTP node response in debug sidebar

## 14. Quality Notes
Validation completed in this workspace:
- Node-RED availability confirmed
- Flow JSON syntax validated

Design notes:
- Middleware logic is deterministic and simple to audit
- Storage is append-only for traceability
- Conversion function guards against invalid inputs

## 15. Future Improvements
- Add schema validation and dead-letter handling for malformed payloads
- Add MQTT QoS and retained message strategy by environment
- Rotate history files and add retention policy
- Add authentication for private broker usage
- Add automated flow tests with simulated MQTT payload suites

## 16. License and Usage
This repository content is for educational and project demonstration purposes.

If this is used in production, add:
- Explicit license file
- Security review
- Secrets management for API keys
