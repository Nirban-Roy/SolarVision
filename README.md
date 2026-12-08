<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f2994a,100:f2c94c&height=180&section=header&text=SolarVision&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Smart%20solar%20energy%20management&descAlignY=58" alt="SolarVision" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)

**[🚀 Live demo](https://nirban-roy.github.io/SolarVision/)**

</div>

A dashboard for solar power in educational buildings, built by Team Archineers.

## ✨ Features

| | |
|---|---|
| 🔋 **Voltages** | Battery and grid-return voltage |
| 🧭 **Panel position** | Tilt and azimuth angles |
| 🤖 **Tilt recommendation** | Uses your location |
| ₹ **Savings** | Estimated cost saved |
| 📈 **Analytics** | Voltage charts |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Panel + ESP32"]):::input --> B["MQTT"]:::process
    L(["Location"]):::input --> C["Dashboard"]:::process
    B --> C
    C --> D[/"Tilt advice"/]:::output
    C --> E[/"Analytics"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/SolarVision.git
```

Then open `index.html` in a web browser.

## 🗂️ Directory structure

```text
SolarVision/
├── analytics.html
├── index.html
└── support.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
