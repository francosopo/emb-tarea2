# emb-tarea2

Environmental monitoring with an ESP32 and a Bosch BME688 sensor. The ESP32 reads the sensor over I2C and sends the readings over serial to a desktop application, which plots them against time:

| Quantity       | Unit                |
| -------------- | ------------------- |
| Temperature    | °C                  |
| Pressure       | Pa                  |
| Humidity       | thousandths of %RH  |
| Gas resistance | Ohm                 |

The project has two parts:

- **Firmware** (`main/`, `components/uart/`): C, built with ESP-IDF.
- **GUI** (`gui/`): Python, built with PyQt5 and pyqtgraph.

## Requirements

- ESP32 board and BME688 sensor
- ESP-IDF 5.x (5.3 or later)
- Python 3

## Wiring

| BME688 | ESP32   |
| ------ | ------- |
| SDA    | GPIO 21 |
| SCL    | GPIO 22 |
| VCC    | 3V3     |
| GND    | GND     |

The firmware expects the sensor at I2C address `0x76`. It does not enable the ESP32 internal pull-ups, so SDA and SCL need pull-up resistors (many breakout boards include them).

## How to run

The commands below are run from the repository root. Replace `/dev/ttyUSB0` with the serial port of your board.

### 1. Flash the firmware

With the ESP-IDF environment loaded, open the configuration menu:

```sh
idf.py menuconfig
```

Set **Component config → ESP System Settings → Main task stack size** to `10000`, then save and exit. The default stack is too small for this firmware.

Build and flash:

```sh
idf.py build
idf.py -p /dev/ttyUSB0 flash
```

Close any serial monitor before starting the GUI, as both use the same port.

### 2. Set up the GUI

```sh
python -m venv venv
source venv/bin/activate
pip install -r gui/requirements.txt
```

Create the file `gui/conf.ini`:

```ini
[DEFAULT]
WINDOW_LENGTH=50

[SERIAL]
PORT=/dev/ttyUSB0
BAUD_RATE=115200
TIMEOUT=1
```

`WINDOW_LENGTH` is the number of samples per transfer. It must match `WINDOW_LENGTH` in `main/bme688.c`.

### 3. Start the GUI

With the ESP32 connected:

```sh
PYTHONPATH=. python gui/main.py
```

Choose a sensor mode (`forced`, `parallel` or `sleep`) and press **Start**.

## Known limitations

- The window does not respond while data is being received, which takes about a minute or more.
- The **Stop** button does not interrupt a transfer.
- All three sensor modes currently run the sensor in forced mode.
- The data type selector (Temperature, Gas, Humidity, Pressure) is not implemented. All four graphs are always shown.

## License

[Apache License 2.0](LICENSE)
