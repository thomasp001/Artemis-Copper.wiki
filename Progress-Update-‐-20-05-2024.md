Today we finished basic functionality, including recording and sending IR codes using the touchscreen. Unfortunately we couldn't implement MQTT or bluetooth due to poor driver support for the M5Stack within Zephyr. This seems mostly due to Zephyr being a young project still under active development.

Troubles encoutered include:
- MQTT API on Zephyr being uncompatible with the Espressif WiFi interface. We sunk a lot of hours into trying to get MQTT working on the M5Core2 in Zephyr.
- UART1 & UART2 not being enabled even with correct device tree changes. We sunk a lot of hours into trying to get UART1 and UART2 working before coming to this conclusion.