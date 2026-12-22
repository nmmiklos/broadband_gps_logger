# Broadband GPS Logger

![Python 3](https://img.shields.io/badge/Python%203-3776AB?style=flat-square&logo=python&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=white) ![ModemManager](https://img.shields.io/badge/ModemManager-455A64?style=flat-square) ![NMEA / CSV](https://img.shields.io/badge/NMEA%20%2F%20CSV-147A55?style=flat-square)

**Personal GPS logging with a compatible mobile broadband modem.**

A small Linux/Python experiment that reads GPS NMEA data from a compatible MBIM modem through ModemManager and saves location observations as CSV for offline review.

## Tested hardware

| Component | Test environment |
| --- | --- |
| Device | HP EliteBook 2170p |
| Broadband modem | Sierra Wireless HP un2430 |
| OS | Arch Linux |
| Kernel | Linux 6.17.9 (original test environment) |

Other modem models and Linux distributions have not been verified by the original README.

## Versions

- `logger_v2.py` — newer Hungarian-language logger.
- `logger` — earlier experimental attempt, with English and Hungarian variants.

## Getting started

The project expects a GPS-capable modem recognized by ModemManager and a Python 3 environment.

For your own device, enable its NMEA location service and run the logger as described below. The modem index may differ from the original test machine.

```bash
sudo mmcli -m 0 --location-enable-gps-nmea
python3 logger_v2.py
```

Use the command from the directory containing the script. Hardware support and permissions may vary.

## Data and privacy

CSV output can include precise location information. Use this project only with your own devices or informed consent, keep location logs private, and review or anonymize them before sharing or uploading them to a visualization service.

## Project status

Experimental personal hardware project; reliability and hardware compatibility are not guaranteed.
