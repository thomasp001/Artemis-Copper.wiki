# Cu3 - Universial IR Remote Control (Internet Connected)

## Project Description

The goal of the project is to create a universal remote via IR control. The features included within the remote include a mobile interface to act as the remote itself and a base node to handle the IR signalling
The application is designed to be controlled via the Home Assistant online dashboard allowing remote connection to the appliances to be possible. 

## Team Members
### Thomas Payne - 46417129
My contribution to this project is centered around the nrf52840, designing and implementing a bluetooth protocol for connection to the M5Core2 and ensuring that the logic for recording, saving and transmitting IR codes is effective. Additionally, I'm responsible for using the home assistant API to create a home assistant integration that connects to the M5Core2 for control of IR devices anywhere in the world.
### Lachlan Johnson - 46979476
My role within the team will be creating the interface for the M5Core2 and connections MQTT connections. This will handle all of the interface control either by the touchscreen UI or the Home Assistant dashboard. This scope was chosen as it is a clear segregation between the functional IR part of the device and the visible front end.


## Key Performance Indicators
### 1. M5Core2 Touchscreen implemented
The M5Core2 has a well thought out touchscreen interface for recording and calling back IR codes.
### 2. IR connection sent to a device
The NRF52840 effectively and predictably can send IR codes to appliances.
### 3. IR connection received from remote control
The NRF52840 can learn IR codes from an existing remote control.
### 4. M5Core2 bluetooth connected to nrf52840 dk
A stable connection between the M5Core2 & nrf52840 exists allowing for two way communication.
### 5. M5Core2 connects to custom home assistant integration
A home assistant integration is created that allows for a variety of button presses to be triggered from a internet facing web dashboard.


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

## Message Protocol Diagram
![image](https://github.com/thomasp001/Artemis-Copper/assets/13398277/78fa68c3-0060-41df-8a05-060ebed9e1c0)



## DIKW Pyramid
Scenario - The power button IR control for a TV is pressed on M5Core2 (from nrf52840 perspective)
![image](https://github.com/thomasp001/Artemis-Copper/assets/13398277/6b4d1e55-4fdf-4bf9-b2e7-5bb868fa76ed)


## Current Progress
- Basic Zephyr implemented on M5Core2
- Researched IR codes and their different implementations, notes taken
- Purchased a TV (Facebook Marketplace)