# TLP (?Thinkpad Laptop Power?) auf Lenovo T14s
https://linrunner.de/tlp/index.html

Für lange Akku-Lebensdauer wird empfohlen Lithium Akkus nicht zu oft auf 100% zu laden. Mit TLP kann eine Ladegrenze ("charge threshold") für den Akku konfiguriert werden. 

## Requirements
> lsb_release -a
```
Ubuntu 21.04
Codenme: hirsute
```
## TLP and passende kernel Treiber installieren


> sudo apt install tlp

Nun einmal `tlp-stat -b` ausführen, man bekommt am Ende einen Hinweis welches kernel Module benötigt wird.

```
$ sudo tlp-stat -b

--- TLP 1.3.1 --------------------------------------------

+++ Battery Features: Charge Thresholds and Recalibrate
natacpi    = active (data, thresholds)
tpacpi-bat = inactive (kernel module 'acpi_call' not installed)
tp-smapi   = inactive (ThinkPad not supported)

+++ ThinkPad Battery Status: BAT0
/sys/class/power_supply/BAT0/manufacturer                   = SMP
/sys/class/power_supply/BAT0/model_name                     = 5B10W139
/sys/class/power_supply/BAT0/cycle_count                    =      1
/sys/class/power_supply/BAT0/energy_full_design             =  57020 [mWh]
/sys/class/power_supply/BAT0/energy_full                    =  57350 [mWh]
/sys/class/power_supply/BAT0/energy_now                     =  57340 [mWh]
/sys/class/power_supply/BAT0/power_now                      =   3399 [mW]
/sys/class/power_supply/BAT0/status                         = Charging

/sys/class/power_supply/BAT0/charge_start_threshold         =     95 [%]
/sys/class/power_supply/BAT0/charge_stop_threshold          =    100 [%]

Charge                                                      =  100.0 [%]
Capacity                                                    =  100.6 [%]

+++ Recommendations
* Install acpi_call kernel module for ThinkPad battery recalibration
```



> sudo apt-get install acpi-call-dkms

> sudo tlp start
```
TLP started in AC mode (auto).
```

## Ladegrenzen (charge thresholds) konfigurieren

> cd /etc/tlp.d

> sudo cp 00-template.conf 01-battery.conf

Das File sollte folgendermassen ausschauen:

```
# 01-battery.conf
# Battery charge thresholds (ThinkPad only).
# May require external kernel module(s), refer to the output of tlp-stat -b.
# Charging starts when the remaining capacity falls below the
# START_CHARGE_THRESH value and stops when exceeding the STOP_CHARGE_THRESH
# value.

START_CHARGE_THRESH_BAT0=75
STOP_CHARGE_THRESH_BAT0=80
```

Nun noch folgende Befehle ausführen:

> echo 80 | sudo tee /sys/class/power_supply/BAT0/charge_start_threshold

> echo 85 | sudo tee /sys/class/power_supply/BAT0/charge_stop_threshold

Hat alles funktioniert dann entlädt man die Batterie einmal unter die 85%. Nun sollte die Ausgabe von `sudo tlp-stat -b`, wenn das Notebook am Strom hängt, folgendermassen ausschauen:

```
--- TLP 1.3.1 --------------------------------------------

+++ Battery Features: Charge Thresholds and Recalibrate
natacpi    = active (data, thresholds)
tpacpi-bat = active (recalibrate)
tp-smapi   = inactive (ThinkPad not supported)

+++ ThinkPad Battery Status: BAT0 (Main / Internal)
/sys/class/power_supply/BAT0/manufacturer                   = SMP
/sys/class/power_supply/BAT0/model_name                     = 5B10W139
/sys/class/power_supply/BAT0/cycle_count                    =      3
/sys/class/power_supply/BAT0/energy_full_design             =  57020 [mWh]
/sys/class/power_supply/BAT0/energy_full                    =  57390 [mWh]
/sys/class/power_supply/BAT0/energy_now                     =  48500 [mWh]
/sys/class/power_supply/BAT0/power_now                      =      0 [mW]
/sys/class/power_supply/BAT0/status                         = Unknown

/sys/class/power_supply/BAT0/charge_start_threshold         =     80 [%]
/sys/class/power_supply/BAT0/charge_stop_threshold          =     85 [%]
tpacpi-bat.BAT0.forceDischarge                              =      0

Charge                                                      =   84.5 [%]
Capacity                                                    =  100.6 [%]

```
