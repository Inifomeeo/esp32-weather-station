# ESP32 Weather Staation
This project demonstrates how to use an ESP32 with a DHT11/DHT22 temperature & humidity sensor and serve the readings over a simple HTTP webserver.

## Directory Structure
| Directory       | Description                                  |
|-----------------|----------------------------------------------|
| build/          | Build output (e.g, object files, executable) |
| docs/           | Documentation (e.g., images)                 |
| main/           | Source files for the application             |
| components/     | Source files for drivers                     |
| components/dht/ | Source files for dht driver                  |

## Configuration
Run `idf.py menuconfig` to set up:

- Wi-Fi Configuration
    - `CONFIG_WIFI_SSID` → Wi-Fi SSID
    - `CONFIG_WIFI_PASSWORD` → Wi-Fi password

- DHT Sensor Configuration
    - `CONFIG_DHT_TYPE` → Choose between `11` (DHT11) or `22` (DHT22)
    - `CONFIG_DHT_GPIO` → GPIO pin number connected to the DHT sensor data line

## Build and Flash
1. Install ESP-IDF
2. Set ESP-IDF environment variables:
```
. $HOME/esp/esp-idf/export.sh
```
3. Clone the repo
```
git clone https://github.com/Inifomeeo/esp32-weather-station.git
cd esp32-weather-station
```
4. Configure project
```
idf.py menuconfig
```
5. Build and flash
```
idf.py set-target esp32
idf.py build
idf.py -p /dev/ttyUSB0 flash
idf.py monitor
```

## Usage
1. On boot, the ESP32 connects to your Wi-Fi (logs show the assigned IP).
2. Open  browser and navigate to:
```
http://<esp32-ip>/
```
