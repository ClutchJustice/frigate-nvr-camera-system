



<div align="center">


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=3,14,25&height=260&section=header&text=FRIGATE%20NVR&fontSize=75&fontColor=ffffff&animation=fadeIn&fontAlignY=42&desc=Next-Generation%20AI%20Camera%20Security&descAlignY=68&descSize=24&descAlign=50" width="100%"/>


<br/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=22&duration=2800&pause=1000&color=0EA5E9&center=true&vCenter=true&width=750&lines=Real-time+AI+object+detection.;Zero-cloud+privacy.;Blazing-fast+local+processing." alt="Typing SVG"/>

<br/><br/>


<a href="https://share.google/Xus7L6Wdg52Whia2n">
  <img src="https://github.com/user-attachments/assets/8dbfed3b-6916-4e64-8d0a-930e1036006d" width="255" height="40" alt="btn-grad-purple"/>
</a>


<br/><br/>

<img src="https://img.shields.io/badge/version-0.13.0-0EA5E9?style=flat-square&logo=semanticrelease&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/license-MIT-0EA5E9?style=flat-square&logo=opensourceinitiative&logoColor=white"/>
<img src="https://img.shields.io/badge/downloads-89K%2B-0284C7?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/status-stable-06D6A0?style=flat-square&logo=checkmarx&logoColor=white"/>

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🛡️ The Ultimate Local Security System

**Frigate NVR Camera System** is a revolutionary, open-source Network Video Recorder designed for real-time AI object detection, completely eliminating the need for cloud subscriptions. 

Traditional security cameras constantly upload your private footage to a remote server, forcing you to pay monthly fees and compromising your privacy. Frigate changes everything. It runs entirely on your local hardware (like a Raspberry Pi or a home server), utilizing Google Coral or CPU-based AI models to detect people, cars, and animals instantly.

It doesn't just record video; it understands it. With deep integration into Home Assistant, you can create advanced automations—like turning on your porch lights only when a *person* is detected, rather than a passing cat. The interface is a beautiful, reactive dashboard that lets you scrub through 24/7 recordings with zero lag, highlighting exactly when and where events occurred.

> 💡 **Why use Frigate?** Because your privacy is not a subscription. Get enterprise-grade AI surveillance without the cloud, the fees, or the data leaks.

<br/>

<table align="center" width="100%" style="border-collapse: collapse; border: 1px solid #0EA5E9; border-radius: 10px;">
<tr style="background-color: #082F49; color: #0EA5E9;">
<th align="center" width="25%" style="padding: 15px;">🧠 AI Detection</th>
<th align="center" width="25%" style="padding: 15px;">☁️ Zero Cloud</th>
<th align="center" width="25%" style="padding: 15px;">⚡ Instant Search</th>
<th align="center" width="25%" style="padding: 15px;">🏠 HA Integration</th>
</tr>
<tr>
<td align="center" style="padding: 15px; color: #ddd;">Detects people, cars, and pets with high accuracy.</td>
<td align="center" style="padding: 15px; color: #ddd;">Your video feeds never leave your local network.</td>
<td align="center" style="padding: 15px; color: #ddd;">Scrub through 4K timelines instantly with pre-roll.</td>
<td align="center" style="padding: 15px; color: #ddd;">Seamless MQTT integration with Home Assistant.</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚡ Why This System Stands Out

<div align="center">

| 🧩 **The Challenge** | 💡 **Our Solution** | 📈 **The Result** |
|:---|:---|:---|
| Cloud cameras invade privacy | **100% Local processing** | Complete data ownership |
| False alarms from motion sensors | **AI object recognition** | Alerts only when it matters |
| Viewing old footage is slow | **Optimized time-lapse UI** | Find events in seconds |
| Monthly subscription fees | **Open-source & free** | Save hundreds of dollars |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Core Features

<div align="center">

| 🎥 **RTSP Support** | 🚀 **Hardware Accel** | 📱 **Mobile Ready** |
|:---:|:---:|:---:|
| Works with almost any IP camera | Uses Coral TPU or GPU for fast AI | Fully responsive UI for phones |

| 🗄️ **24/7 Recording** | 🔔 **MQTT Alerts** | 🎨 **Custom Zones** |
|:---:|:---:|:---:|
| Continuous capture with event markers | Trigger external smart home devices | Define zones to ignore streets or trees |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🖼️ System Interface

<div align="center">

<img width="1675" height="939" alt="8c60da2a-6e89-41bc-b057-15b403e7094f" src="https://github.com/user-attachments/assets/8a0e2b66-d9a3-4b44-a807-61cb4e74d1e7" />

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🚀 Quick Start

> **Three steps. Under five minutes. Requires Docker.**

### 1️⃣ Create a config file
Create a `config.yml` file in your directory to define your cameras and MQTT settings.

```yaml
mqtt:
  host: 192.168.1.100
cameras:
  front_door:
    ffmpeg:
      inputs:
        - path: rtsp://user:pass@192.168.1.50:554/stream
```

### 2️⃣ Run the Docker container
Start the Frigate container, mounting your config and storage folders.

```bash
docker run -d \
  --name frigate \
  --restart=unless-stopped \
  -v /path/to/config:/config \
  -v /path/to/storage:/media \
  -p 5000:5000 \
  ghcr.io/blakeblackshear/frigate:stable
```

### 3️⃣ Access the dashboard
Open your browser and navigate to `http://localhost:5000` to see your live feeds.

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚙️ How It Works

<div align="center">

| Layer | Responsibility | Tech |
|:---|:---|:---|
| 📹 **Ingest Engine** | Decodes RTSP streams via FFmpeg | `FFmpeg` |
| 🧠 **AI Detector** | Analyzes frames for objects | `TensorRT` / `Coral` |
| 🗄️ **Storage** | Saves video clips and snapshots | `SQLite` / Disk |
| 🖥️ **Frontend** | Reactive UI and timeline scrubbing | `React` / `Vite` |

</div>

Frigate uses a dedicated process to keep the video streams alive, and a separate process to run the AI inference. It only triggers recording when the AI detects a specific object (like a person), saving massive amounts of disk space.

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧠 Pro Tips

<table align="center" width="100%">
<tr>
<td width="50%">

**For best performance**
- 🚀 Get a Google Coral USB Accelerator for zero-CPU AI.
- 💾 Use an SSD for the database and a large HDD for recordings.
- 🎥 Lower the camera substream resolution to 720p for the AI to analyze.
- 🌐 Keep your cameras on a separate VLAN for security.

</td>
<td width="50%">

**For Home Assistant**
- 🏠 Add the Frigate integration via HACS.
- 🔔 Use MQTT to trigger automations (e.g., turn on lights).
- 📱 Send snapshots to your phone via the HA app.
- 🎨 Create custom zones for your driveway or porch.

</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ❓ Frequently Asked Questions

<details>
<summary><b>Do I need a powerful server?</b></summary>

Not necessarily. Frigate runs incredibly well on a Raspberry Pi 4 or a mini PC. However, if you want to process multiple 4K cameras, you should invest in a Google Coral TPU or a dedicated GPU.
</details>

<details>
<summary><b>Does it support Wi-Fi cameras?</b></summary>

Yes, as long as the camera supports the RTSP or RTMP protocol. Avoid using cloud-only cameras like Ring or Nest, as they do not provide local RTSP streams.
</details>

<details>
<summary><b>How much storage do I need?</b></summary>

It depends on the number of cameras and resolution. A 1TB drive can hold about 2 weeks of 24/7 recording for two 1080p cameras. Frigate can be configured to only keep recordings that have detected events.
</details>

<details>
<summary><b>Can I access it remotely?</b></summary>

Yes, but you should never expose the Frigate port directly to the internet. Use a VPN (like Tailscale or WireGuard) or the Home Assistant Cloud (Nabu Casa) for secure remote access.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an issue on the GitHub repository. Include your hardware specs, camera model, and the relevant log output from the Docker container.
</details>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📜 License & Disclaimer

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

<br/>

<div align="center">

<a href="https://share.google/Xus7L6Wdg52Whia2n">
  <img src="https://github.com/user-attachments/assets/8dbfed3b-6916-4e64-8d0a-930e1036006d" width="255" height="40" alt="btn-grad-purple"/>
</a>

<br/><br/>

**⭐ If this system secured your home — star the repo!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=3,14,25&height=140&section=footer&text=Detect.+Record.+Protect.&fontSize=22&fontColor=0EA5E9" width="100%"/>

</div>














