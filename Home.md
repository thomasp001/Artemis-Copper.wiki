# Cu3 - Universial IR Remote Control (Internet Connected)

## Project Description

The goal of the project is to create a universal remote via IR control. The features included within the remote include a mobile interface to act as the remote itself and a base node to handle the IR signalling
The application is designed to be controlled via the Home Assistant online dashboard allowing remote connection to the appliances to be possible. 

## Key Performance Indicators
1. M5Core2 Touchscreen implemented 
2. IR connection sent to a device
3. IR connection received from remote
4. M5Core2 MQTT connected to nrf52840 dk 
5. nrf52840 dk handles communication from m5core2 MQTT and IR transceiver simultaneously

## Equipment Required
- nrf52840 dk board
- M5Core2
- IR Transmitter
- IR Reciever
- 2 devices capable of IR control and corresponding remotes

 ## System Overview
MQTT Connection between M5Core2, NRF52840 DK Board and Home Assistant online dashboard
IR Transceiver control between appliances
![image](https://github.com/thomasp001/Artemis-Copper/assets/13398277/d22e64ba-83d5-4866-9177-3a99ac2ac77d)



## DIKW Pyramid
Scenario - The power button IR control for a TV is pressed on M5Core2 (from nrf52840 perspective)
![image](https://github.com/thomasp001/Artemis-Copper/assets/13398277/6b4d1e55-4fdf-4bf9-b2e7-5bb868fa76ed)


## Current Progress
- Basic Zephyr implemented on M5Core2
- nrf52840 can receive IR signals
- Purchased a TV (Facebook Marketplace)