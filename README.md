<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:050810,50:0d2137,100:1a4a6b&height=260&section=header&text=SHESHA%20IDRO&fontSize=64&fontColor=00d4ff&fontAlignY=40&desc=Autonomous%20Aerial%20%26%20Ground%20Systems%20·%20Defence%20·%20Agriculture%20·%20Education&descAlignY=62&descColor=7ecfff&animation=twinkling" width="100%" alt="Shesha IDRO"/>

<img src="assets/hud.svg" width="100%" alt="Animated demo telemetry HUD"/>

<p>
  <img src="https://img.shields.io/badge/STATUS-OPERATIONAL-00ff88?style=for-the-badge&labelColor=0a0f1a"/>
  <img src="https://img.shields.io/badge/DGCA-APPROVED-00d4ff?style=for-the-badge&labelColor=0a0f1a"/>
  <img src="https://img.shields.io/badge/DRDO-PARTNER-e63946?style=for-the-badge&labelColor=0a0f1a"/>
  <img src="https://img.shields.io/badge/MADE%20IN-INDIA%20🇮🇳-ff9933?style=for-the-badge&labelColor=0a0f1a"/>
</p>

<p>
  <a href="https://idro.in"><img src="https://img.shields.io/badge/🛡️%20Defence-idro.in-00d4ff?style=for-the-badge&labelColor=0a0f1a"/></a>
  <a href="https://www.idroeducation.com"><img src="https://img.shields.io/badge/🎓%20Education-idroeducation.com-00ff88?style=for-the-badge&labelColor=0a0f1a"/></a>
</p>

<sub><b>Navigate:</b>
<a href="#-fleet">Fleet</a> ·
<a href="#-system-architecture">Architecture</a> ·
<a href="#-technology-stack">Stack</a> ·
<a href="#-repositories">Repositories</a> ·
<a href="#-idro-education">Education</a> ·
<a href="#-sectors">Sectors</a> ·
<a href="#-compliance">Compliance</a> ·
<a href="#-contact">Contact</a></sub>

</div>

---

## ◈ About

> **Shesha IDRO** is the engineering home of **IDRO** — an Indian defence-tech company building autonomous aerial and ground systems, from combat-ready UAVs to the educational kits that train the next generation of engineers.

| | Division | Mission |
|---|---|---|
| 🛡️ | **IDRO Defence Systems** · [idro.in](https://idro.in) | MIL-SPEC UAVs, quadruped robots and autonomous ground systems for defence, agriculture and infrastructure |
| 🎓 | **IDRO Education** · [idroeducation.com](https://www.idroeducation.com) | STEM kits, drone and robotics courses, school innovation labs |

---

## ◈ Fleet

<details open>
<summary><b>🚁 Aerial systems (UAV)</b></summary>

| System | Class | Key spec | Mission |
|---|---|---|---|
| 🚁 **Varuna Sowdha** | Agriculture UAV | 10 L tank · 20–30 ac/day | Precision crop spraying |
| 🌾 **Bhoomi Rakshak** | Heavy agri UAV | 20 L tank · 30–40 ac/day | Large-scale farm operations |
| 📡 **Bhoomi Darpan** | Survey UAV | 90–120 min · 5,000 m alt | LiDAR + 3D mapping |
| 🗺️ **Dandakaranya** | Compact survey | 60 min · 3,000 m alt | Field survey and recon |
| 📦 **Garuda Vahak** | Delivery UAV | 5 kg payload · 30 km range | Last-mile logistics |
| 🔥 **Agni Pathra** | Firefighting UAV | 15 L retardant · 640×512 IR | Urban and forest fires |
| 🎬 **Vimana Drishya** | Cinema UAV | 6K/8K · RED / Arri / Sony | Aerial cinematography |

</details>

<details open>
<summary><b>🤖 Ground systems (UGV)</b></summary>

| System | Class | Key spec | Mission |
|---|---|---|---|
| 🐾 **HORUS Robodog** | Quadruped robot | 12 km/h · 90 min · 5 kg | Border recon and security |
| 🤖 **ARGUS 4WD** | Ground robot | PTZ HD + IR · encrypted link | Security patrol |

</details>

---

## ◈ System Architecture

How a typical IDRO mission moves data from the aircraft to the operator.

```mermaid
flowchart LR
    subgraph AIR["Aircraft"]
        FC["Flight controller<br/>STM32 · ArduPilot / PX4"]
        CC["Companion computer<br/>Raspberry Pi · ROS 2"]
        PL["Payloads<br/>LiDAR · Thermal IR · Multispectral · RTK GPS"]
        PL --> CC
        CC <--> FC
    end

    subgraph LINK["Encrypted link"]
        MAV["MAVLink"]
        MQ["MQTT telemetry"]
    end

    subgraph GROUND["Ground & cloud"]
        GCS["IDRO GCS<br/>QGroundControl-based"]
        VIS["Vision pipeline<br/>YOLOv8 · DeepSORT"]
        DATA["Mission data<br/>logs · NDVI · 3D maps"]
    end

    FC --> MAV --> GCS
    CC --> MQ --> DATA
    CC --> VIS
    VIS --> GCS
    GCS --> DATA
```

### Mission lifecycle

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Preflight: mission uploaded
    Preflight --> Launch: checks passed
    Preflight --> Plan: checks failed
    Launch --> Execute
    Execute --> Execute: waypoint / payload action
    Execute --> ReturnToHome: mission complete or failsafe
    ReturnToHome --> Land
    Land --> Analyse: logs and payload data
    Analyse --> [*]
```

---

## ◈ Technology Stack

<div align="center">

| Layer | Technologies |
|---|---|
| ⚡ **Flight and embedded** | ![ArduPilot](https://img.shields.io/badge/ArduPilot-MAVLink-1a4a6b?style=flat-square) ![PX4](https://img.shields.io/badge/PX4-Autopilot-0d2137?style=flat-square) ![ROS2](https://img.shields.io/badge/ROS2-Robotics-22314e?style=flat-square&logo=ros&logoColor=00d4ff) ![FreeRTOS](https://img.shields.io/badge/FreeRTOS-RTOS-1a4a6b?style=flat-square) ![STM32](https://img.shields.io/badge/STM32-FC-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![RPi](https://img.shields.io/badge/Raspberry%20Pi-Companion-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white) |
| 🧠 **AI and vision** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8-Detection-00FFFF?style=flat-square&labelColor=0a0f1a) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-Edge%20AI-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) |
| 🌐 **Ground control and web** | ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![QGC](https://img.shields.io/badge/QGroundControl-GCS-1a4a6b?style=flat-square) ![MQTT](https://img.shields.io/badge/MQTT-Telemetry-660066?style=flat-square) ![Node](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| 📡 **Sensors and payloads** | ![LiDAR](https://img.shields.io/badge/LiDAR-3D%20Mapping-00d4ff?style=flat-square&labelColor=0a0f1a) ![NDVI](https://img.shields.io/badge/Multispectral-NDVI-006400?style=flat-square&labelColor=0a0f1a) ![RTK](https://img.shields.io/badge/RTK%20GPS-2cm-ff9933?style=flat-square&labelColor=0a0f1a) ![IR](https://img.shields.io/badge/Thermal%20IR-640×512-e63946?style=flat-square&labelColor=0a0f1a) |

</div>

---

## ◈ Mission Record

<div align="center">

| 🎯 **500+** | 🏭 **Zero** | 🔬 **8+ yrs** | 👥 **120+** |
|:---:|:---:|:---:|:---:|
| missions completed | enterprise-ops failures | indigenous R&D | engineers |

| 🎓 **5,000+** | 🏫 **50+** | 📦 **1,000+** |
|:---:|:---:|:---:|
| students trained | school STEM labs | kits shipped |

</div>

---

## ◈ Repositories

> 🔐 Defence-grade development: several repositories are private to protect indigenous IP.

<details>
<summary><b>🛡️ Defence systems</b></summary>

| Repository | Description | Visibility |
|---|---|---|
| 🔒 `idro-flight-core` | Custom flight-controller firmware (STM32 + ArduPilot fork) | Private |
| 🔒 `horus-locomotion` | Quadruped gait planning and dynamic balance | Private |
| 🔒 `idro-gcs` | Ground control station with encrypted MAVLink telemetry | Private |
| 🔒 `vision-pipeline` | Real-time detection and tracking (YOLOv8 + DeepSORT) | Private |
| 🔒 `argus-nav` | 4WD autonomous navigation (ROS 2 + costmaps) | Private |
| 📂 `idro-telemetry-logger` | Open MAVLink telemetry logger and flight-data analyser | Public |
| 📂 `ndvi-field-mapper` | NDVI processing and prescription-map generator | Public |

</details>

<details>
<summary><b>🎓 Education systems</b></summary>

| Repository | Description | Status |
|---|---|---|
| 📂 `idro-edu-platform` | Student LMS, kit tracking and course management (PHP + MySQL) | Active |
| 📂 `stem-kit-firmware` | Arduino / ESP32 starter firmware for robotics kits | Public |
| 📂 `drone-sim-classroom` | Browser-based drone flight simulator | Public |
| 📂 `idro-robocode` | Block-based + Python robot programming environment | Active |

</details>

---

## ◈ IDRO Education

```mermaid
flowchart LR
    A["🟢 Beginner<br/>STEM kits from ₹799<br/>DIY builds"] --> B["🟡 Intermediate<br/>Robotics courses<br/>Electronics · Coding logic"]
    B --> C["🔴 Advanced<br/>Drone build and fly<br/>AI vision · Autonomy"]
    C --> D["🚀 Future IDRO engineers"]
```

**Courses:** Robotics · Drone · Electronics · AI and Coding
**Kits:** Worm Robot · Military Tank · Balanced Car · Twin-Engine Aircraft · Windmill
**Programs:** School STEM labs · Live mentorship · Competition teams

[🚀 Courses](https://www.idroeducation.com/courses) · [🛒 Shop kits](https://www.idroeducation.com/shop) · [🏫 Set up a STEM lab](https://www.idroeducation.com/idro-lab)

---

## ◈ Sectors

| 🛡️ Defence | 🌾 Agriculture | 🏗️ Infrastructure | 🏙️ Government |
|---|---|---|---|
| Border surveillance | Variable-rate spraying | Pipeline and powerline inspection | Disaster response and SAR |
| Tactical recon | NDVI crop mapping | Bridge and dam assessment | Traffic and crowd monitoring |
| Counter-UAS | Irrigation management | Tower and antenna survey | Forest-fire detection |
| EOD and CBRN response | Pest and disease detection | 3D mapping and modelling | Emergency response |

---

## ◈ Compliance

<div align="center">

![DGCA](https://img.shields.io/badge/DGCA-UAS%20Operator%20Certified-00d4ff?style=for-the-badge&labelColor=0a0f1a)
![DRDO](https://img.shields.io/badge/DRDO-Defence%20R%26D%20Partner-e63946?style=for-the-badge&labelColor=0a0f1a)
![ISO](https://img.shields.io/badge/ISO%209001-2015-00ff88?style=for-the-badge&labelColor=0a0f1a)
![NSIC](https://img.shields.io/badge/NSIC-MSME%20Registered-ff9933?style=for-the-badge&labelColor=0a0f1a)
![GeM](https://img.shields.io/badge/GeM-Govt%20Marketplace-7ecfff?style=for-the-badge&labelColor=0a0f1a)
![Startup India](https://img.shields.io/badge/Startup%20India-DPIIT%20Recognised-ff6b35?style=for-the-badge&labelColor=0a0f1a)

</div>

---

## ◈ GitHub Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=sheshathiri&show_icons=true&theme=dark&bg_color=0a0f1a&title_color=00d4ff&icon_color=00ff88&text_color=7ecfff&border_color=1a4a6b" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sheshathiri&layout=compact&theme=dark&bg_color=0a0f1a&title_color=00d4ff&text_color=7ecfff&border_color=1a4a6b" height="165"/>

</div>

---

## ◈ Contact

<div align="center">

| Channel | Defence Systems | Education |
|---|---|---|
| 🌐 Website | [idro.in](https://idro.in) | [idroeducation.com](https://www.idroeducation.com) |
| 📧 Email | [contact@idro.in](mailto:contact@idro.in) | — |
| 💬 WhatsApp | [Defence enquiry](https://wa.me/919944805799) | [Education enquiry](https://wa.me/919585674952) |
| 📱 Social | — | [Instagram](https://www.instagram.com/idroeducation/) · [YouTube](https://www.youtube.com/@idroeducation) · [Facebook](https://www.facebook.com/idroeducation) |
| 📍 Location | India (HQ) | 72, Mettu Street, Puducherry 605502 |

[![Request Defence Demo](https://img.shields.io/badge/🛡️%20Request%20Defence%20Demo-idro.in-00d4ff?style=for-the-badge&labelColor=0a0f1a)](https://idro.in/#contact)
[![Book Education Demo](https://img.shields.io/badge/🎓%20Book%20Education%20Demo-idroeducation.com-00ff88?style=for-the-badge&labelColor=0a0f1a)](https://www.idroeducation.com/book-demo)

Security researcher? See [SECURITY.md](SECURITY.md).

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a4a6b,100:050810&height=100&section=footer" width="100%"/>

<sub>IDRO DEFENCE SYSTEMS PVT. LTD. · Indigenous IP · Built in India 🇮🇳</sub>

</div>
