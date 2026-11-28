<div align="center">

# Orthosie-I | Wi-Fi Web Dashboard Demonstrator

**A browser-based monitoring and control example for the Würth Elektronik Orthosie-I (ESP32-C3)**

[![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP32--C3-orange)](https://platformio.org/)
[![Framework](https://img.shields.io/badge/Framework-Arduino-blue)](https://www.arduino.cc/)
[![Connectivity](https://img.shields.io/badge/Connectivity-Wi--Fi%20%2B%20MQTT-red)](https://www.we-online.com/en/components/products/ORTHOSIE-I)

**[Browse the application source](C3-Webpage/src/main.cpp)** · **[View the dashboard HTML](C3-Webpage/include/SuperMon.h)** · **[Official Orthosie-I product page](https://www.we-online.com/en/components/products/ORTHOSIE-I)**

</div>

---

## Hardware at a glance

<table>
<tr>
<td align="center" width="50%">
<a href="https://www.we-online.com/en/components/products/ORTHOSIE-I">
<img src="https://www.we-online.com/apps/services/image.cfm?crop=0x300x2400x1800&amp;dt=1&amp;resize=1080x810&amp;source=jpg1%2Fwth1pi1563_01.jpg" width="350" alt="Würth Elektronik Orthosie-I and Stephano-I radio modules" />
</a>
<br/><b>Orthosie-I radio module</b><br/>
<sub>2617011022000 · Manufacturer promotional image also showing Stephano-I</sub>
</td>
<td align="center" width="50%">
<a href="https://www.we-online.com/en/components/products/ORTHOSIE-I">
<img src="https://uk.farnell.com/productimages/standard/en_GB/4695916-40.jpg" width="300" alt="Würth Elektronik Orthosie-I evaluation kit 2617029022001" />
</a>
<br/><b>Orthosie-I EV-Kit</b><br/>
<sub>2617029022001 · Product photograph hosted by Farnell</sub>
</td>
</tr>
</table>

**Evaluation hardware:** the standard [Orthosie-I EV-Kit](https://www.we-online.com/en/components/products/ORTHOSIE-I) (order code **2617029022001**) provides a development board with an Orthosie-I module mounted. Check the [official evaluation-board manual](https://www.we-online.com/components/products/manual/UM_Stephano-I_Orthosie-I_EV_261702902x001%20%28rev1.3%29.pdf) for jumpers, interfaces, power connections and flashing arrangements. The documented kit uses **two USB connections**: one for power and one for programming.

> **Image note:** images are linked to third-party/manufacturer websites rather than checked into this repository. If they stop displaying, consult the linked official product page and EV-Kit manual.

## What does the example do?

The Orthosie-I runs its own HTTP server. From a browser on the same Wi-Fi network, you can observe two analogue channels and control digital/PWM outputs without installing a dedicated mobile app. The firmware also contains an MQTT client which can publish measurements to a configured broker.

| Demonstrated function | Implementation in the code |
| --- | --- |
| Browser dashboard | Embedded HTML, CSS and JavaScript in [`SuperMon.h`](C3-Webpage/include/SuperMon.h) |
| Network connectivity | Wi-Fi **station mode** by default; **soft access point** option in source |
| Analogue monitoring | GPIO **0** and **1**, shown as raw ADC readings and approximate voltages |
| PWM output | GPIO **3**, slider-driven 8-bit PWM, nominal 10 kHz |
| Browser controls | Two button endpoints to toggle example digital outputs |
| Web data updates | `/xml` returns XML for dynamic on-page updates |
| MQTT | Publishes `VoltsA0` and `VoltsA1` to a configured broker |
| Visual feedback | Example NeoPixel control on GPIO **8**; board wiring must be checked |

**Important:** the example's displayed fan RPM is *calculated from the PWM setting*; it is **not measured tachometer feedback**. ADC voltage conversion is illustrative and should not be treated as calibrated instrumentation.

### System overview

```mermaid
flowchart LR
    A[Analogue inputs\nGPIO0 / GPIO1] --> B[Orthosie-I\nESP32-C3]
    B --> C[HTTP dashboard\nPhone / laptop]
    C -->|Slider / buttons| B
    B --> D[PWM / GPIO outputs]
    B -->|MQTT publications| E[Local MQTT broker]
```

## Hardware and software requirements

- **Würth Elektronik Orthosie-I** module (2617011022000), preferably on the **Orthosie-I EV-Kit** (2617029022001).
- Suitable USB cables, a computer and the board-specific USB/serial drivers if required.
- Visual Studio Code with the [PlatformIO IDE](https://platformio.org/install/ide?install=vscode), or PlatformIO Core.
- A 2.4 GHz Wi-Fi network for the default **station-mode** configuration.
- An accessible MQTT broker for the **current unmodified firmware**. The source attempts to connect to MQTT during startup; if the broker cannot be reached, it may remain in a retry loop before starting the web server.
- Optional external circuits for the ADC inputs and GPIO/PWM outputs. Observe **3.3 V logic limits**, permissible ADC range, drive-current limits and the evaluation-board pinout.

## Get started with PlatformIO

**1. Download the project**

```bash
git clone https://github.com/Cubyte1/Orthosie-I-Demo-Webpage.git
cd Orthosie-I-Demo-Webpage/C3-Webpage
```

The actual application lives in **`C3-Webpage/`**. Open that directory in VS Code, rather than assuming the top-level `platformio.ini` is the only configuration.

**2. Check the PlatformIO configuration**

The supplied [`platformio.ini`](C3-Webpage/platformio.ini) uses:

```ini
[env:esp32-c3-devkitc-02]
platform = espressif32
board = esp32-c3-devkitc-02
framework = arduino
```

The environment is an ESP32-C3 development-board target used for the Orthosie-I demonstration. Confirm that its flash, pins and upload settings match your exact EV-board/revision. The original configuration hard-codes `upload_port = com10`; change it to your COM port, or remove the line to allow automatic port selection.

**3. Configure network and MQTT settings**

Edit [`C3-Webpage/src/main.cpp`](C3-Webpage/src/main.cpp):

```cpp
#define USE_INTRANET
#define LOCAL_SSID "Your Wifi SSID"
#define LOCAL_PASS "Your Wifi SSID Password"
const char* mqtt_server = "Your local MQTT Broker IP eg. 192.168.1.100";
```

Also replace the placeholder MQTT username/password used in `mqtt.connect(...)` with credentials for your *local test broker*. **Do not commit real Wi-Fi credentials, passwords or tokens to a public repository.** For production or shared work, move credentials into a private, ignored configuration file and improve connection handling.

- **Station mode:** keep `#define USE_INTRANET`. The Orthosie-I joins your existing Wi-Fi network, and its IP address is printed to serial.
- **Access-point mode:** comment out `#define USE_INTRANET`. The example advertises `Wurth-Electronics` with the example password in the source and configures a local IP address. **MQTT startup is not conditional on the Wi-Fi mode**, so AP mode may still require changes to the MQTT connection logic before the web page becomes available.

**4. Build and flash**

```bash
pio run
pio run -t upload
pio device monitor -b 115200
```

Or use the equivalent PlatformIO buttons in VS Code. If uploading fails, check the EV-Kit's BOOT / RESET sequence, jumper configuration, USB port and selected COM port using the evaluation-board manual.

**5. Open the dashboard**

Read the IP address from the serial monitor and browse to:

```text
http://<device-ip-address>/
```

Move the PWM slider, observe the analogue values and test the two example button actions **only after checking what is connected to each GPIO**.

## HTTP endpoints and signals

| Endpoint | Purpose |
| --- | --- |
| `/` | Serves the dashboard HTML |
| `/xml` | Returns current state and analogue measurements |
| `/UPDATE_SLIDER` | Updates the PWM command using the `VALUE` argument |
| `/BUTTON_0` | Toggles the first demonstration output |
| `/BUTTON_1` | Toggles the second demonstration output |

The source includes GPIO assignments for the ADC inputs, PWM output, digital output and NeoPixel. Review `PIN_FAN`, `PIN_LED`, `PIN_A0`, `PIN_A1` and `PIN_OUTPUT` in `main.cpp` before connecting hardware. **GPIO3 is also listed as an I²C SCL macro in this source**, so that allocation must be revisited before adding an I²C sensor.

## Extending the project with Würth sensors

Sensor-driver source files for **WSEN-HIDS, WSEN-ITDS, WSEN-PADS and WSEN-TIDS** are present in [`C3-Webpage/lib/src/`](C3-Webpage/lib/src/). However, the main firmware as currently published **does not initialise these sensors or display their readings**. The following is a possible next development step, **not an implemented feature**.

<p align="center">
<a href="https://www.we-online.com/en/components/products/SENSOR_FEATHERWING_SENS">
<img src="https://raw.githubusercontent.com/WurthElektronik/FeatherWings/main/SensorFeatherWing/docs/assets/SensorFeatherWing.png" width="360" alt="Würth Elektronik Sensor FeatherWing evaluation board" />
</a><br/>
<sub>Würth Elektronik Sensor FeatherWing (2501000201291) — optional platform for future sensor integration</sub>
</p>

A useful expansion would read one or more FeatherWing sensors over I²C, display the values in the existing browser UI and publish sensor telemetry to MQTT. Before implementing this, resolve the **GPIO3 PWM/I²C pin conflict**, select appropriate I²C pins, check bus pull-ups and voltage compatibility, initialise the sensors and add browser/MQTT variables.

**Official references:** [Sensor FeatherWing documentation and examples](https://github.com/WurthElektronik/FeatherWings/tree/main/SensorFeatherWing) · [Orthosie-I datasheets and evaluation kits](https://www.we-online.com/en/components/products/ORTHOSIE-I).

## Repository structure

```text
Orthosie-I-Demo-Webpage/
├── README.md                     ← this guide
├── platformio.ini                ← duplicate project configuration
└── C3-Webpage/                   ← main PlatformIO application
    ├── platformio.ini
    ├── src/main.cpp              ← Wi-Fi, HTTP, ADC, PWM and MQTT logic
    ├── include/SuperMon.h        ← dashboard HTML, CSS and JavaScript
    ├── lib/src/                  ← Würth sensor drivers (not yet used in main)
    └── test/
```

## Limitations and engineering considerations

- **Demonstration software only.** The project is a learning and evaluation example, not validated production firmware.
- **Wi-Fi + MQTT startup:** the MQTT broker is required by the current startup path and may block normal operation if it is unreachable.
- **GPIO allocation:** pin assignments depend on the board. Check especially GPIO3 shared between PWM and an I²C SCL macro, and GPIO8 used for the NeoPixel.
- **Security:** the code contains example access-point credentials; the web controls do not implement application-level authentication, and HTTP is unencrypted. Do not expose the demonstration to the public internet or an untrusted network.
- **ADC values:** nominal 3.3 V / 4096 conversion is a convenient approximation, not a calibrated measurement.
- **Measured vs simulated data:** fan RPM is inferred from the slider, not read from a tachometer.
- **Software dependencies:** the PlatformIO configuration lists web-server, MQTT, JSON and LED libraries. Library/core version changes may require API updates; a fresh build on current toolchains has not been verified for this README revision.

## Credits and attribution

This project adapts a [webpage demonstration by Kris Kasprzak](https://www.youtube.com/watch?v=pL3dhGtmcMY) to the Würth Elektronik Orthosie-I module. The original source file retains the **MIT Licence notice and attribution to Kris Kasprzak**. Please preserve applicable original copyright and licence notices when redistributing or modifying code.

**Würth Elektronik product images** remain the property of their respective rights holders; product and evaluation-board imagery is linked from the manufacturer's material and Farnell's product listing. This is an independent example, **not an official Würth Elektronik reference design**.

---

<div align="center">

**From an ESP32-C3 wireless module to a practical browser-based engineering demonstrator.**

[Orthosie-I products and evaluation hardware](https://www.we-online.com/en/components/products/ORTHOSIE-I) · [Project source code](C3-Webpage/src/main.cpp)

</div>
