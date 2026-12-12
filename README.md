# Smart Home Model Project

An IoT-enabled architectural Smart Home model built with **MicroPython** on an **IPST-WiFi (ESP32)** and **iRover (iKB-1)** expansion board. Crafted from architectural balsa wood with all electronics concealed beneath the base, the system hosts a real-time **Web Dashboard** over local Wi-Fi to monitor sensors and control home automation mechanisms.

![MicroPython](https://img.shields.io/badge/MicroPython-ESP32-2B2728?style=flat&logo=micropython&logoColor=white)
![Hardware](https://img.shields.io/badge/Hardware-IPST--WiFi%20%2B%20iRover-00979D?style=flat)
![Frontend](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20Bootstrap%205-7952B3?style=flat&logo=bootstrap&logoColor=white)


<p align="center">
  <img width="2048" height="1152" alt="849f8d8b-709a-4749-aeea-da7e91e844f4" src="https://github.com/user-attachments/assets/9d1c1815-1b9e-46c6-ae20-475286fa330d" />
  <img width="2048" height="1152" alt="228dc76a-63eb-49f3-abd8-8e506dad6791" src="https://github.com/user-attachments/assets/42bdbbb6-08e5-4769-8414-4e7cf8730677" />
  <img src="https://github.com/user-attachments/assets/9d1c1815-1b9e-46c6-ae20-475286fa330d" alt="Smart Home Balsa Wood Model1" width="48%">
  <img src="https://github.com/user-attachments/assets/42bdbbb6-08e5-4769-8414-4e7cf8730677" alt="Smart Home Balsa Wood Model2" width="48%">
</p>

---

## Key Features

### 1. Dual-Servo Smart Fence Gate
* **Smooth Motion Control:** Custom incremental servo stepping algorithm prevents jerky movements and reduces mechanical stress on the balsa wood gates.
* **Quick Lock/Unlock & Custom Angles:** Toggle full open/close via a lock-styled switch or fine-tune each gate panel independently (`0°–180°`) using real-time sliders.
* **Busy-State Locking:** Automatically disables UI controls while servos are in motion to prevent conflicting commands.

### 2. Indoor RGB Lighting (NeoPixel)
* **Custom Color Picker:** Controls a 12-LED NeoPixel strip inside the house with a hex-to-RGB converter and dynamic color-name display.
* **Party Mode:** Randomizes individual LED colors across the strip for ambient lighting effects.

### 3. Automatic Outdoor Perimeter Lighting
* **Real-Time Light Sensing:** Continuously monitors ambient light via an LDR sensor to automatically toggle 3 perimeter LEDs around the house.
* **Dynamic Threshold & Visualization:** Adjust the light sensitivity threshold (`0–4095`) directly from the dashboard, paired with a live progress bar and threshold marker.

### 4. Rain-Sensing Automated Clothesline
* **Retractable Mechanism:** A servo-driven rotating rack smoothly retracts clothes inside the house when triggered.
* **Repurposed Rain Detection:** Adapts a soil moisture sensor mounted on the roof to detect rainfall. In **Auto Mode**, the system automatically retracts the clothesline once moisture exceeds the user-defined threshold (`0–4095`).

---

## Hardware & Pinout

The physical house is constructed from **architectural balsa wood**, with the **IPST-WiFi**, **iRover (iKB-1)** expansion board, and wiring neatly tucked underneath the baseplate. The IPST-WiFi's onboard OLED displays the Wi-Fi connection status and local IP address on boot.

| Component | Function | Pin / Port | Board |
| :--- | :--- | :--- | :--- |
| **Servo Motor (Gate 1)** | Left fence gate panel | `Servo 10` | iRover (iKB-1) |
| **Servo Motor (Gate 2)** | Right fence gate panel | `Servo 12` | iRover (iKB-1) |
| **Servo Motor (Clothesline)** | Retractable clothes rack | `Servo 11` | iRover (iKB-1) |
| **NeoPixel (12 LEDs)** | Indoor RGB lighting | `GPIO 19` | IPST-WiFi |
| **NeoPixel (3 LEDs)** | Onboard LEDs (initialized OFF) | `GPIO 12` | IPST-WiFi |
| **LEDs (x3)** | Outdoor perimeter lights | `i5`, `i6`, `GPIO 5` | iKB-1 / IPST-WiFi |
| **LDR Sensor** | Ambient light detection | `Analog 32` | IPST-WiFi |
| **Soil Moisture Sensor** | Roof-mounted rain detection | `Analog 33` | IPST-WiFi |

---

## System Architecture

* **Multi-Threaded Firmware (`_thread`):** Separates the HTTP web server, LDR sensor polling, moisture sensor polling, and servo actuation into concurrent threads so hardware movements never block the web interface.
* **Lightweight Web Server:** Built using MicroPython's raw `socket` library listening on port `80`, serving both the HTML dashboard and JSON REST endpoints.
* **Responsive Dashboard:** Styled with **Bootstrap 5** and custom CSS (`style.css`, served via jsDelivr CDN). Uses the **Fetch API** to poll `/data` every 2 seconds and update live sensor progress bars every 500 ms.

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the Smart Home Web Dashboard HTML |
| `GET` | `/data` | Returns JSON telemetry (sensor values, device states, busy flags) |
| `POST` | `/gate` | Opens or closes the dual-servo fence gate |
| `POST` | `/anglegate` | Sets custom target angles `[gate1, gate2]` for the fence gates |
| `POST` | `/indoor` | Toggles indoor NeoPixel lighting ON/OFF |
| `POST` | `/color` | Updates the indoor NeoPixel hex color |
| `POST` | `/party` | Toggles indoor RGB Party Mode |
| `POST` | `/outdoor` | Enables or disables automatic outdoor lighting |
| `POST` | `/ldrval` | Updates the LDR light threshold (`0–4095`) |
| `POST` | `/clothesre` | Manually extends or retracts the clothesline |
| `POST` | `/ClothesReAutoModeStates` | Toggles rain-sensing Auto Mode for the clothesline |
| `POST` | `/moistval` | Updates the rain/moisture threshold (`0–4095`) |

---

## Project Structure

```text
├── main.py      # MicroPython firmware, multi-threaded sensor loops, and HTTP web server
└── style.css    # Custom dashboard styling (loaded via jsDelivr CDN)
