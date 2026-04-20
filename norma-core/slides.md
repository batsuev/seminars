# NormaCore

<!-- npx reveal-md --host 0.0.0.0 --port 5252 --highlight-theme github --theme solarized slides.md -o ouput.html -->

Physical operations platform

---

## Core Philosophy

Development-first experience.

---

- **Just works**: Zero dependencies, zero pain.
- **Lightweight**: Deploy on anything from a Raspberry Pi to a workstation.
- **Every bit matters**: We save the entire stack of data.

---

### Resilient Plug & Play

- **Instant Discovery**: SO101, ElRobot, and UVC cameras initialize on contact.
- **Hot-Swappable**: Disconnect/Connect without system crashes or reboots.
- **Auto-Resume**: Data capture continues the millisecond you re-plug.

---

### The Data Pipeline

- **Max Speed**: Raw sensor capture with zero throttling
- **High Performance**: Optimized TCP/Shared Memory for fast inference
- **NormFS Storage**: Local compression and encryption
- **Cloud Storage**: synchronization for long-term archival and fleet-wide analysis

---

### NormFS – Robotics-First Database

- **High-Frequency Capture**: every byte from all available sensors.
- **Dataset "Views"**: Instead of moving files, create a virtual view over recorded history.
- **Comprehensive Telemetry**: Track not just position, but motor temperatures, current spikes, and bus latency for deep debugging.
- **Full Lifetime History**: Every second of the robot's life is searchable and replayable.

---

### Robot & Sensor agnostic

- **Agnostic Design**: Works with diverse robots and sensors.
- **Cross-Platform**: Monitor via laptop, tablet, or smartphone.
- **Network Ready**: Operates over any connection, from WiFi to 5G.
- **Open Roadmap**: ROS2 layer, IP cameras, and OpenArm coming soon.

---

### Supported robots/sensors: 

- LeRobot SO101
- ElRobot
- uvc usb cameras
- [in progress] ip cameras
- [in progress] OpenArm
- [in progress] ROS2 compatibility layer

---

### Developer API

- **Unified Access**: Live and historical data available through a single API.
- **Eventbus Architecture**: Subscribe, Read, and Write with ease.
- **Protobuf Powered**: Fast, structured, and consistent data wrapping.

---

### Student program

Write to hello@normacore.dev with contact and project details and we can send you ElRobot set

---

### Hardware

- ElRobot: 7+1 DoF, fully 3D-printed, ~$220, ~14h print time
- Parallel jaw gripper: modular, works with LeRobot SO-101
- Leader + follower arms for teleoperation / imitation learning out of the box

---

### Links

- **GitHub**: https://github.com/norma-core/norma-core
- **X**: https://x.com/norma_core_dev
- **LinkedIn**: https://www.linkedin.com/company/normacore
