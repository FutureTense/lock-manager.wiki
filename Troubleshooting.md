# Troubleshooting

## Missing Sensors
If you are not seeing your `User Code`, `Access Control`, `Alarm Type`, or `Alarm Level`, please note in `ozw` they are disabled by default as the preferred method is to use the `Home Security` sensor. Enabling these sensors does not break anything and allows the automations to accurately process the lock information.

## Code Slots
The code slots are updated every 5 seconds internally in Home Assistant, this method does not poll the lock and wake it up resulting in battery drain.

## Unable to set codes
This usually occurs due to the `allow_automations` boolean being off. This should only turn off when your ZWave network is down or you've just restarted Home Assistant (only the old `zwave` integration). If it's showing as off, please check the [**Additional Steps**](https://github.com/FutureTense/lock-manager/wiki/Additional-Steps) page for corrections to automations to help resolve this.

