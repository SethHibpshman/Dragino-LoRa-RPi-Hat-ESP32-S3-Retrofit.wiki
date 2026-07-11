# MeshCore Node — Complete Build Guide

## Dragino LoRa GPS HAT + ESP32-S3-DevKitC-1-N16R8

A complete guide for building fully-featured MeshCore nodes using a Dragino LoRa GPS HAT (SX1276, 915MHz) and an ESP32-S3-DevKitC-1-N16R8 development board. Covers three node roles: a **Repeater** (headless, GPS-enabled, extends mesh range), a **Companion Radio (BLE)** (Bluetooth, OLED display, button, buzzer, GPS), and a **Companion Radio (USB)** (wired serial instead of Bluetooth — same features otherwise).

---

## Hardware Required

|Component|Details|
|---|---|
|Microcontroller|ESP32-S3-DevKitC-1-N16R8 (16MB Flash, 8MB OPI PSRAM)|
|LoRa/GPS Module|Dragino LoRa GPS HAT (SX1276, 915MHz, L80 GPS)|
|Display|SSD1306 0.96" OLED (128×64, I2C) — companion radio only|
|Button|Momentary tactile switch — companion radio only|
|Buzzer|Passive buzzer — companion radio only|
|Jumper Wires|Female-to-female|
|Antenna|915MHz LoRa antenna (SMA connector)|
|USB Cable|Data-capable USB-C|

> This guide is written for the **915MHz** version of the Dragino HAT used in North America. If you have a 868MHz version change `LORA_FREQ=915.0` to your regional frequency.

> **Critical:** The ESP32-S3-N16R8 uses GPIO 35, 36, and 37 internally for OPI PSRAM. Never use these for external wiring.

> **Critical:** Always connect the 915MHz antenna to the LoRa SMA connector before powering on. Transmitting without an antenna can permanently damage the SX1276.

---

## Wiring

The Dragino HAT does not plug directly into the ESP32-S3. Use female-to-female jumper wires between the HAT's GPIO header and the ESP32-S3 board pins.

### LoRa/GPS — Required for All Node Roles

|Dragino HAT Pin|Function|ESP32-S3 GPIO|Board Label|
|---|---|---|---|
|3.3V|Power|3V3|3V3|
|GND|Ground|GND|GND|
|LoRa_NSS|SPI Chip Select|GPIO 5|5|
|LoRa_MOSI|SPI MOSI|GPIO 11|11|
|LoRa_MISO|SPI MISO|GPIO 13|13|
|SCK|SPI Clock|GPIO 12|12|
|DIO0|LoRa IRQ|GPIO 4|4|
|DIO1|LoRa IRQ|GPIO 6|6|
|DIO2|LoRa IRQ|GPIO 7|7|
|RESET|LoRa Reset|GPIO 14|14|
|GPS_TXD|GPS data out|GPIO 17|17|
|GPS_RXD|GPS data in|GPIO 18|18|

### SSD1306 Display — Companion Radio Only (BLE and USB)

|SSD1306 Pin|ESP32-S3 GPIO|Board Label|
|---|---|---|
|VCC|3V3|3V3|
|GND|GND|GND|
|SDA|GPIO 8|8|
|SCL|GPIO 9|9|

### Button — Companion Radio Only (BLE and USB)

|Button leg|ESP32-S3 GPIO|Board Label|
|---|---|---|
|One leg|GPIO 3|3|
|Other leg|GND|GND|

No external resistor needed — internal pull-up is enabled in firmware.

### Buzzer — Companion Radio Only (BLE and USB)

|Buzzer Pin|ESP32-S3 GPIO|Board Label|
|---|---|---|
|+|GPIO 16|16|
|-|GND|GND|

---

## Button Usage

The single button handles all UI navigation via click patterns:

|Action|Result|
|---|---|
|Single click|Wake screen / cycle to next screen|
|Double click|Go back|
|Triple click|Toggle buzzer mute|

---

## Software Setup

### Prerequisites

- Windows 10/11
- VS Code installed
- Git installed — verify with `git --version` in terminal. Download from git-scm.com if missing.

### Step 1 — Install PlatformIO

1. Open VS Code
2. Click the **Extensions** icon in the left sidebar
3. Search **PlatformIO IDE** and click Install
4. Restart VS Code when prompted
5. A house icon appears in the left sidebar when ready

### Step 2 — Clone MeshCore

Open a terminal in VS Code (**Terminal → New Terminal**):

```
git clone https://github.com/meshcore-dev/MeshCore.git
cd MeshCore
```

Open the folder: **File → Open Folder → select MeshCore → Open**

---

## Creating the Custom Board Variant

All commands run in the VS Code terminal from inside the MeshCore folder.

### Step 3 — Create the variant folder

```
cp -r variants/lilygo_t3s3_sx1276 variants/dragino_esp32s3
```

### Step 4 — Create DraginoESP32S3Board.h

Create `variants/dragino_esp32s3/DraginoESP32S3Board.h`:

```cpp
#pragma once

#include <helpers/ESP32Board.h>

class DraginoESP32S3Board : public ESP32Board {
public:
  uint32_t getIRQGpio() override {
    return P_LORA_DIO_0;
  }
};
```

### Step 5 — Replace target.h

Replace entire contents of `variants/dragino_esp32s3/target.h`:

```cpp
#pragma once

#define RADIOLIB_STATIC_ONLY 1
#include <RadioLib.h>
#include <helpers/radiolib/RadioLibWrappers.h>
#include <DraginoESP32S3Board.h>
#include <helpers/radiolib/CustomSX1276Wrapper.h>
#include <helpers/AutoDiscoverRTCClock.h>

#if ENV_INCLUDE_GPS
  #include <helpers/sensors/EnvironmentSensorManager.h>
#else
  #include <helpers/SensorManager.h>
#endif

#ifdef DISPLAY_CLASS
  #include <helpers/ui/SSD1306Display.h>
  #include <helpers/ui/MomentaryButton.h>
#endif

extern DraginoESP32S3Board board;
extern WRAPPER_CLASS radio_driver;
extern AutoDiscoverRTCClock rtc_clock;

#if ENV_INCLUDE_GPS
  extern EnvironmentSensorManager sensors;
#else
  extern SensorManager sensors;
#endif

#ifdef DISPLAY_CLASS
  extern DISPLAY_CLASS display;
  extern MomentaryButton user_btn;
#endif

bool radio_init();
mesh::LocalIdentity radio_new_identity();
```

### Step 6 — Replace target.cpp

Replace entire contents of `variants/dragino_esp32s3/target.cpp`:

```cpp
#include <Arduino.h>
#include "target.h"

DraginoESP32S3Board board;

#if defined(P_LORA_SCLK)
  static SPIClass spi;
  RADIO_CLASS radio = new Module(P_LORA_NSS, P_LORA_DIO_0, P_LORA_RESET, P_LORA_DIO_1, spi);
#else
  RADIO_CLASS radio = new Module(P_LORA_NSS, P_LORA_DIO_0, P_LORA_RESET, P_LORA_DIO_1);
#endif

WRAPPER_CLASS radio_driver(radio, board);

ESP32RTCClock fallback_clock;
AutoDiscoverRTCClock rtc_clock(fallback_clock);

#if ENV_INCLUDE_GPS
  #include <helpers/sensors/MicroNMEALocationProvider.h>
  #include <helpers/sensors/EnvironmentSensorManager.h>
  MicroNMEALocationProvider nmea(Serial1, &rtc_clock);
  EnvironmentSensorManager sensors(nmea);
#else
  SensorManager sensors;
#endif

#ifdef DISPLAY_CLASS
  DISPLAY_CLASS display;
  MomentaryButton user_btn(PIN_USER_BTN, 1000, true, true);
#endif

bool radio_init() {
#if defined(PIN_BOARD_SDA) && defined(PIN_BOARD_SCL)
  Wire.begin(PIN_BOARD_SDA, PIN_BOARD_SCL);
#endif

  fallback_clock.begin();
  rtc_clock.begin(Wire);

#if ENV_INCLUDE_GPS
  Serial1.begin(9600, SERIAL_8N1, PIN_GPS_RX, PIN_GPS_TX);
#endif

#if defined(P_LORA_SCLK)
  spi.begin(P_LORA_SCLK, P_LORA_MISO, P_LORA_MOSI);
  return radio.std_init(&spi);
#else
  return radio.std_init();
#endif
}

mesh::LocalIdentity radio_new_identity() {
  RadioNoiseListener rng(radio);
  return mesh::LocalIdentity(&rng);
}
```

### Step 7 — Create the custom board JSON

Create a `boards/` folder in the root MeshCore directory, then create `boards/dragino_esp32s3_n16r8.json`:

```json
{
  "build": {
    "arduino": {
      "memory_type": "qio_opi"
    },
    "core": "esp32",
    "extra_flags": "-DARDUINO_ESP32S3_DEV -DARDUINO_RUNNING_CORE=1 -DARDUINO_EVENT_RUNNING_CORE=1 -DBOARD_HAS_PSRAM",
    "f_cpu": "240000000L",
    "f_flash": "80000000L",
    "flash_mode": "qio",
    "hwids": [["0x303A", "0x1001"]],
    "mcu": "esp32s3",
    "variant": "esp32s3"
  },
  "connectivity": ["wifi", "bluetooth"],
  "frameworks": ["arduino", "espidf"],
  "name": "Dragino ESP32-S3 N16R8",
  "upload": {
    "flash_size": "16MB",
    "maximum_ram_size": 327680,
    "maximum_size": 16777216,
    "require_upload_port": true,
    "speed": 460800
  },
  "url": "https://www.espressif.com/en/products/socs/esp32-s3",
  "vendor": "Espressif"
}
```

This is required because the standard ESP32-S3 board definition does not know about the R8 OPI PSRAM. Without it the board crashes on boot.

### Step 8 — Replace the variant platformio.ini

Replace entire contents of `variants/dragino_esp32s3/platformio.ini`. This version adds a third environment, `dragino_esp32s3_companion_radio_usb`, alongside the original two. It is identical to the BLE companion environment except it **omits `BLE_PIN_CODE`** — that's the flag `examples/companion_radio/main.cpp` checks to decide between `SerialBLEInterface` and plain `ArduinoSerialInterface` (wired USB serial). No changes to `main.cpp` are needed; the fallback branch that handles USB already exists there.

> **Watch the section header.** Each environment must start with its own `[env:...]` line. If the `[env:dragino_esp32s3_companion_radio_usb]` header is missing, mistyped, or accidentally pasted in the middle of the BLE block, PlatformIO merges the two sections and throws `DuplicateOptionError: option 'extends' ... already exists`. Copy the block below exactly, including the blank line and header before it.

```ini
[dragino_esp32s3]
extends = esp32_base
board = dragino_esp32s3_n16r8
board_build.arduino.memory_type = qio_opi
build_flags =
  ${esp32_base.build_flags}
  -I variants/dragino_esp32s3
  -D P_LORA_DIO_0=4
  -D P_LORA_DIO_1=6
  -D P_LORA_NSS=5
  -D P_LORA_RESET=14
  -D P_LORA_SCLK=12
  -D P_LORA_MISO=13
  -D P_LORA_MOSI=11
  -D RADIO_CLASS=CustomSX1276
  -D WRAPPER_CLASS=CustomSX1276Wrapper
  -D SX127X_CURRENT_LIMIT=120
  -D LORA_TX_POWER=20
  -D PIN_BOARD_SDA=8
  -D PIN_BOARD_SCL=9
  -D PIN_GPS_RX=17
  -D PIN_GPS_TX=18
  -D ENV_INCLUDE_GPS=1
build_src_filter = ${esp32_base.build_src_filter}
  +<../variants/dragino_esp32s3>
  +<helpers/sensors>

[env:dragino_esp32s3_repeater]
extends = dragino_esp32s3
build_flags =
  ${dragino_esp32s3.build_flags}
  -D LORA_FREQ=915.0
  -D ADVERT_NAME='"Dragino Repeater"'
  -D ADVERT_LAT=0.0
  -D ADVERT_LON=0.0
  -D ADMIN_PASSWORD='"password"'
  -D MAX_NEIGHBOURS=50
  -D PERSISTANT_GPS=1
build_src_filter = ${dragino_esp32s3.build_src_filter}
  +<../examples/simple_repeater>
lib_deps =
  ${esp32_base.lib_deps}
  ${esp32_ota.lib_deps}
  stevemarple/MicroNMEA @ ^2.0.6

[env:dragino_esp32s3_companion_radio_ble]
extends = dragino_esp32s3
build_flags =
  ${dragino_esp32s3.build_flags}
  -D LORA_FREQ=915.0
  -D MAX_CONTACTS=350
  -D MAX_GROUP_CHANNELS=40
  -D BLE_PIN_CODE=123456
  -D OFFLINE_QUEUE_SIZE=256
  -D PIN_USER_BTN=3
  -D PIN_BUZZER=16
  -D PIN_OLED_RESET=-1
  -D DISPLAY_ADDRESS=0x3C
  -D DISPLAY_CLASS=SSD1306Display
  -I examples/companion_radio/ui-new
build_src_filter = ${dragino_esp32s3.build_src_filter}
  +<helpers/esp32/*.cpp>
  +<helpers/ui/SSD1306Display.cpp>
  +<helpers/ui/MomentaryButton.cpp>
  +<helpers/ui/buzzer.cpp>
  +<../examples/companion_radio/*.cpp>
  +<../examples/companion_radio/ui-new/*.cpp>
lib_deps =
  ${esp32_base.lib_deps}
  densaugeo/base64 @ ~1.4.0
  adafruit/Adafruit SSD1306 @ ^2.5.13
  end2endzone/NonBlockingRTTTL @ ^1.3.0
  stevemarple/MicroNMEA @ ^2.0.6

[env:dragino_esp32s3_companion_radio_usb]
extends = dragino_esp32s3
build_flags =
  ${dragino_esp32s3.build_flags}
  -D LORA_FREQ=915.0
  -D MAX_CONTACTS=350
  -D MAX_GROUP_CHANNELS=40
  -D OFFLINE_QUEUE_SIZE=256
  -D PIN_USER_BTN=3
  -D PIN_BUZZER=16
  -D PIN_OLED_RESET=-1
  -D DISPLAY_ADDRESS=0x3C
  -D DISPLAY_CLASS=SSD1306Display
  -I examples/companion_radio/ui-new
build_src_filter = ${dragino_esp32s3.build_src_filter}
  +<helpers/esp32/*.cpp>
  +<helpers/ui/SSD1306Display.cpp>
  +<helpers/ui/MomentaryButton.cpp>
  +<helpers/ui/buzzer.cpp>
  +<../examples/companion_radio/*.cpp>
  +<../examples/companion_radio/ui-new/*.cpp>
lib_deps =
  ${esp32_base.lib_deps}
  densaugeo/base64 @ ~1.4.0
  adafruit/Adafruit SSD1306 @ ^2.5.13
  end2endzone/NonBlockingRTTTL @ ^1.3.0
  stevemarple/MicroNMEA @ ^2.0.6
```

### Step 9 — Replace examples/companion_radio/main.cpp

Replace entire contents of `examples/companion_radio/main.cpp`. This file is shared by **both** the BLE and USB companion environments — no per-environment edits needed. It already picks the serial transport based on which build flags are defined:

```cpp
#include <Arduino.h>
#include <Mesh.h>
#include "MyMesh.h"

static uint32_t _atoi(const char* sp) {
  uint32_t n = 0;
  while (*sp && *sp >= '0' && *sp <= '9') {
    n *= 10;
    n += (*sp++ - '0');
  }
  return n;
}

#if defined(NRF52_PLATFORM) || defined(STM32_PLATFORM)
  #include <InternalFileSystem.h>
  #if defined(QSPIFLASH)
    #include <CustomLFS_QSPIFlash.h>
    DataStore store(InternalFS, QSPIFlash, rtc_clock);
  #else
  #if defined(EXTRAFS)
    #include <CustomLFS.h>
    CustomLFS ExtraFS(0xD4000, 0x19000, 128);
    DataStore store(InternalFS, ExtraFS, rtc_clock);
  #else
    DataStore store(InternalFS, rtc_clock);
  #endif
  #endif
#elif defined(RP2040_PLATFORM)
  #include <LittleFS.h>
  DataStore store(LittleFS, rtc_clock);
#elif defined(ESP32)
  #include <SPIFFS.h>
  DataStore store(SPIFFS, rtc_clock);
#endif

#ifdef ESP32
  #ifdef WIFI_SSID
    #include <helpers/esp32/SerialWifiInterface.h>
    SerialWifiInterface serial_interface;
    #ifndef TCP_PORT
      #define TCP_PORT 5000
    #endif
  #elif defined(BLE_PIN_CODE)
    #include <helpers/esp32/SerialBLEInterface.h>
    SerialBLEInterface serial_interface;
  #elif defined(SERIAL_RX)
    #include <helpers/ArduinoSerialInterface.h>
    ArduinoSerialInterface serial_interface;
    HardwareSerial companion_serial(1);
  #else
    #include <helpers/ArduinoSerialInterface.h>
    ArduinoSerialInterface serial_interface;
  #endif
#elif defined(NRF52_PLATFORM)
  #ifdef BLE_PIN_CODE
    #include <helpers/nrf52/SerialBLEInterface.h>
    SerialBLEInterface serial_interface;
  #else
    #include <helpers/ArduinoSerialInterface.h>
    ArduinoSerialInterface serial_interface;
  #endif
#elif defined(STM32_PLATFORM)
  #include <helpers/ArduinoSerialInterface.h>
  ArduinoSerialInterface serial_interface;
#else
  #error "need to define a serial interface"
#endif

#ifdef DISPLAY_CLASS
  #include "UITask.h"
  UITask ui_task(&board, &serial_interface);
#endif

StdRNG fast_rng;
SimpleMeshTables tables;
MyMesh the_mesh(radio_driver, fast_rng, rtc_clock, tables, store
   #ifdef DISPLAY_CLASS
      , &ui_task
   #endif
);

void halt() {
  while (1) ;
}

#if defined(ESP32) && defined(WIFI_SSID)
  bool wifi_needs_reconnect = false;
  unsigned long last_wifi_reconnect_attempt = 0;
#endif

void setup() {
  Serial.begin(115200);

  board.begin();

  if (!radio_init()) { halt(); }

  fast_rng.begin(radio_driver.getRngSeed());

  SPIFFS.begin(true);
  store.begin();
  the_mesh.begin(false);

#if defined(BLE_PIN_CODE)
  serial_interface.begin(BLE_NAME_PREFIX, the_mesh.getNodePrefs()->node_name, the_mesh.getBLEPin());
#elif defined(SERIAL_RX)
  companion_serial.setPins(SERIAL_RX, SERIAL_TX);
  companion_serial.begin(115200);
  serial_interface.begin(companion_serial);
#else
  serial_interface.begin(Serial);
#endif

  the_mesh.startInterface(serial_interface);
  sensors.begin();

#ifdef DISPLAY_CLASS
  DisplayDriver* disp = NULL;
  if (display.begin()) {
    disp = &display;
    disp->startFrame();
    disp->drawTextCentered(disp->width() / 2, 28, "Loading...");
    disp->endFrame();
  }
  ui_task.begin(disp, &sensors, the_mesh.getNodePrefs());
#endif

  board.onBootComplete();
}

void loop() {
  the_mesh.loop();
  sensors.loop();
#ifdef DISPLAY_CLASS
  ui_task.loop();
#endif
  rtc_clock.tick();

  if (!the_mesh.hasPendingWork()) {
#if defined(NRF52_PLATFORM)
    board.sleep(0);
#endif
  }

#if defined(ESP32) && defined(WIFI_SSID)
  if (wifi_needs_reconnect && (millis() - last_wifi_reconnect_attempt > 10000)) {
    WiFi.disconnect();
    WiFi.reconnect();
    last_wifi_reconnect_attempt = millis();
  }
#endif
}
```

---

## Building and Flashing

PlatformIO's `pio` command is run using the full path on Windows. In PowerShell, use `&` to invoke a quoted path, or the command won't be recognized:

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" <command>
```

If you're in Git Bash / WSL / macOS / Linux instead of PowerShell, the original form works directly:

```
~/.platformio/penv/Scripts/pio.exe <command>
```

The commands below use the PowerShell form. Swap in the `~/...` form if you're on a different shell.

### Build only (no flash)

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_companion_radio_ble
```

### Build and flash — Companion Radio (BLE)

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_companion_radio_ble --target upload
```

### Build and flash — Companion Radio (USB)

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_companion_radio_usb --target upload
```

### Build and flash — Repeater

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_repeater --target upload
```

### If upload fails to connect

Hold the **BOOT** button on the ESP32-S3 while plugging in USB, then run the upload command again.

### Serial monitor

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" device monitor --port COM7 --baud 115200
```

Replace `COM7` with your actual port. Find it with:

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" device list
```

For the **USB companion build**, the same COM port used for flashing is also the port the MeshCore desktop/companion app or serial monitor will use afterward — since the companion protocol now runs over that same USB serial connection instead of Bluetooth.

### Clean build cache

```powershell
& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_companion_radio_ble --target clean
```

---

## Switching Between Roles

You can reflash the same hardware as any role at any time. The firmware overwrites completely.

|Role|Flash Command|
|---|---|
|Companion Radio (BLE)|`& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_companion_radio_ble --target upload`|
|Companion Radio (USB)|`& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_companion_radio_usb --target upload`|
|Repeater|`& "$HOME\.platformio\penv\Scripts\pio.exe" run -e dragino_esp32s3_repeater --target upload`|

---

## Guide A — Repeater Node

A repeater is headless — no Bluetooth, no display, no phone needed. It listens for mesh packets, forwards them to extend network range, and beacons its GPS coordinates continuously.

**Best deployed:** high location with good line of sight — rooftop, upper floor, outdoor pole. Leave it powered and unattended.

**Wiring required:** LoRa wires + GPS wires only. No display, button, or buzzer needed.

### Customization

Edit these lines in `[env:dragino_esp32s3_repeater]` build_flags:

```ini
-D ADVERT_NAME='"My Repeater"'
-D ADMIN_PASSWORD='"mypassword"'
```

Rebuild and reflash after any change.

### GPS behavior

The L80 GPS takes 1–5 minutes outdoors to acquire its first fix. Once locked the repeater automatically beacons coordinates to the mesh. No configuration needed.

---

## Guide B — Companion Radio Node (BLE)

A companion radio connects to your phone via Bluetooth and acts as the LoRa radio for the MeshCore app. The OLED display shows node status, messages, and GPS. The button navigates the UI. The buzzer alerts on new messages.

**Best used:** carried with you or kept near your phone.

**Wiring required:** all wires — LoRa, GPS, SSD1306, button, and buzzer.

### Connecting to the MeshCore App

1. Download the MeshCore app from **meshcore.co.uk/apps.html**
2. Open the app and tap **Add Device**
3. Select your node from the Bluetooth scan list
4. Enter PIN: **123456**
5. Set your node name when prompted

### Changing the BLE PIN

Edit in `[env:dragino_esp32s3_companion_radio_ble]` build_flags:

```ini
-D BLE_PIN_CODE=123456
```

Change to any 6-digit number, rebuild and reflash.

### GPS on Companion Radio

The companion radio uses the hardware GPS to include your coordinates in mesh adverts sent to other nodes. This works independently of the phone's GPS. Take the device outside for 1–5 minutes to acquire a fix. GPS status is shown on the display.

---

## Guide C — Companion Radio Node (USB)

A USB companion radio has the exact same features as the BLE version — OLED display, button, buzzer, GPS — but talks to the companion app over a **wired USB serial connection** instead of Bluetooth. Choose this if BLE has been unreliable on your build, if you want a wired connection to a PC-based MeshCore client, or if you'd rather avoid Bluetooth pairing entirely.

**Best used:** connected to a PC, single-board computer, or any host that talks serial rather than Bluetooth.

**Wiring required:** all wires — LoRa, GPS, SSD1306, button, and buzzer. Identical wiring to the BLE build; only the firmware environment differs.

### How it differs from the BLE build

The `dragino_esp32s3_companion_radio_usb` environment is identical to `dragino_esp32s3_companion_radio_ble` except it **omits `-D BLE_PIN_CODE=123456`**. Looking at `main.cpp`:

```cpp
#elif defined(BLE_PIN_CODE)
  #include <helpers/esp32/SerialBLEInterface.h>
  SerialBLEInterface serial_interface;
...
#else
  #include <helpers/ArduinoSerialInterface.h>
  ArduinoSerialInterface serial_interface;
#endif
```

Without `BLE_PIN_CODE` defined, the build falls through to `ArduinoSerialInterface`, and later:

```cpp
#else
  serial_interface.begin(Serial);
#endif
```

...the companion protocol runs over the native `Serial` (USB) connection instead of Bluetooth.

### Connecting to the MeshCore App / Client

1. Plug the node into your PC via USB.
2. Note the COM port (Windows) or `/dev/tty*` device (macOS/Linux) it enumerates as.
3. In whichever MeshCore client supports serial connections, choose the serial/USB connection option and select that port at 115200 baud.
4. There is no BLE pairing step and no PIN — the wired connection itself is the trust boundary.

### GPS on Companion Radio (USB)

Identical to the BLE build — the hardware GPS is used regardless of which serial transport is active. Take the device outside for 1–5 minutes to acquire a fix. GPS status is shown on the display.

---

## Key Hardware Notes

**PSRAM pin conflict:** GPIO 35, 36, and 37 are used internally for OPI PSRAM on the N16R8 variant. Using these for external connections causes an immediate silent crash on boot. The pin assignments in this guide avoid them entirely.

**Custom board JSON required:** The standard `esp32-s3-devkitc-1` PlatformIO board definition does not know about the R8 PSRAM. The custom `boards/dragino_esp32s3_n16r8.json` with `"memory_type": "qio_opi"` is required or the board crashes with a PSRAM ID error.

**I2C must be initialized manually:** The ESP32 Arduino framework defaults Wire to GPIO 21/22. `Wire.begin(8, 9)` is called explicitly in `radio_init()` to use the correct pins for the SSD1306.

**SSD1306 reset pin conflict:** The default `PIN_OLED_RESET` in MeshCore is GPIO 21. This is overridden to `-1` (no dedicated reset pin) in the build flags to avoid conflicts.

**Button pull-up:** Buttons are wired to GND. The MomentaryButton constructor is called with `pulldownup=true` to enable the internal pull-up resistor.

**GPS baud rate:** The L80 GPS module on the Dragino HAT runs at 9600 baud on UART. Serial1 is initialized at `9600, SERIAL_8N1` on GPIO 17/18.

**Flash usage:** The companion radio firmware (BLE or USB) uses approximately 92% of the 1.25MB default partition. If future features cause a flash overflow, switch to a larger partition scheme in the board JSON.

**BLE vs USB is a build-time choice, not a runtime one:** You cannot switch between BLE and USB companion modes without reflashing — each is a separate PlatformIO environment with a different serial transport compiled in.

---

## File Structure

```
MeshCore/
├── boards/
│   └── dragino_esp32s3_n16r8.json         ← Custom board definition (PSRAM fix)
├── examples/
│   └── companion_radio/
│       └── main.cpp                        ← Modified for this build (shared by BLE and USB)
└── variants/
    └── dragino_esp32s3/
        ├── DraginoESP32S3Board.h           ← Board IRQ class
        ├── target.h                         ← Hardware declarations
        ├── target.cpp                       ← Hardware implementation
        └── platformio.ini                   ← Build environments (repeater, BLE, USB)
```

The root `platformio.ini` automatically discovers the variant via `extra_configs = variants/*/platformio.ini` — no changes needed there.

---

## Troubleshooting

|Symptom|Cause|Fix|
|---|---|---|
|Board reboots immediately, no serial output|Wrong board definition or PSRAM conflict|Ensure `boards/dragino_esp32s3_n16r8.json` exists and `board = dragino_esp32s3_n16r8` is set|
|`PSRAM ID read error: 0x00ffffff`|Wrong memory type|Ensure `"memory_type": "qio_opi"` in board JSON and `board_build.arduino.memory_type = qio_opi` in platformio.ini|
|`Radio init result: FAILED`|SPI wiring issue|Double-check all 10 LoRa wires against the wiring table|
|Screen blank|I2C not initialized or wrong address|Ensure `Wire.begin(8,9)` is in `radio_init()`, `PIN_OLED_RESET=-1`, and `DISPLAY_ADDRESS=0x3C` in build flags|
|Button not responding|Pull-up not enabled|Ensure MomentaryButton constructor uses `(PIN_USER_BTN, 1000, true, true)`|
|Node not visible in MeshCore app|Repeater firmware flashed|Reflash as companion radio (BLE or USB)|
|BLE device not appearing|Companion radio crashed|Check serial monitor for crash location|
|No serial/COM port appears (USB build)|Board not enumerating, or wrong build|Confirm you flashed `dragino_esp32s3_companion_radio_usb`, and try a different USB cable/port|
|GPS not working|Wiring or baud rate issue|Verify GPIO 17/18 wires and that `Serial1.begin(9600, SERIAL_8N1, 17, 18)` is in `radio_init()`|
|No GPS fix|Normal indoors|Take outside, wait 1–5 minutes|
|Upload fails|Board not in download mode|Hold BOOT button while plugging in USB|
|`pio` not found|PlatformIO not in PATH|Use full path, invoked with `&` in PowerShell: `& "$HOME\.platformio\penv\Scripts\pio.exe"`|
|`DuplicateOptionError: option 'extends' ... already exists` when running `pio`|A new `[env:...]` section header is missing or malformed in `platformio.ini`, so PlatformIO merged two environments into one|Open `variants\dragino_esp32s3\platformio.ini` and confirm each environment starts with its own `[env:name]` line on its own line, with a blank line separating it from the previous section|

---

_Built and tested June 2026 — MeshCore (meshcore-dev/MeshCore), PlatformIO espressif32@6.11.0, RadioLib 7.7.1, ESP32-S3-DevKitC-1-N16R8, Dragino LoRa GPS HAT v1.0. Updated July 2026 to add the USB companion radio option._