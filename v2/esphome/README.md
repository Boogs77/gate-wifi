# Firmware (ESPHome)

`wifi_gate_control.yaml` is a copy of the configuration running on the installed gate
(December 2026), with secrets and network addresses replaced. Pins are the same on the 2021
board and on rev. 02. This copy has not been compiled separately.

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill it in (never commit it).
2. Set `address` of the `dallas_temp` sensor to the one of your DS18B20 (printed in the log).
3. First flash over serial on the bare module: `esphome run wifi_gate_control.yaml`.
   Later updates go over WiFi.

The native API is encrypted, OTA updates ask for a password and the web page asks for a login,
with firmware upload from the page disabled.

`dark.js` forces the dark theme of the ESPHome web page.

Licensed under the [MIT license](LICENSE).
