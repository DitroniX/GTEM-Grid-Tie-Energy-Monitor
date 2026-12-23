# GTEM ESP32 ATM90E26 Energy Monitor SDK

<!-- ditronix-project-overview -->
GTEM is the original ESP32 and ATM90E26 energy-monitoring project, retained alongside links to its newer alternatives.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/gtem/) · [Code docs](https://docs.ditronix.net/code/GTEM-Grid-Tie-Energy-Monitor/) · [GitHub Wiki](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/wiki/Updates) · [Discussions](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Generation | Superseded board; current alternatives are listed below. |
| Controller and meter | ESP32-WROOM and ATM90E26. |
| Sensing | Current-clamp input and isolated low-voltage AC reference. |
| Peripherals | EEPROM, OLED connection, opto input and user GPIO. |
| Resources | Original setup information and firmware examples. |
<!-- /ditronix-project-at-a-glance -->

### NOTE: This version has now been superseded by:

- [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-s3-ai/)
- [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-six/)
- [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-plus/)
- [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-nb-iot/)
- [EPEM E32](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/epem/)
- [EPEM E36](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/epem/)
- [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-pihat/)
- [IPEM PiHat Lite](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-pihat/)

**[Compare DitroniX mains power and energy monitors](https://ditronix.net/pages/compare-mains-power-energy-monitors)** to choose a model for your sensing, connectivity and control requirements. Features and outputs differ between models.

The S3-AI, SIX, Plus, NB-IoT and EPEM models include embedded MCUs. PiHat and PiHat Lite use a Raspberry Pi or another external controller.

This repository retains documentation and firmware for the original GTEM board.

-----------



GTEM Overview
![Display-Type-B](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/blob/main/Datasheets%20and%20Information/GTEM%20Power%20Energy%20Monitor%20Board%20Overview.jpg?raw=true)

GTEM 'What Is In The Shipping Box'
![Display-Type-B](https://ditronix.net/wp-content/uploads/2023/07/GTEM-ESP32-ATM90E26-In-The-Box-scaled.jpg?raw=true)

**DitroniX.net Power Energy Monitor Boards SDK Overview**
![Display-Type-B](https://ditronix.net/wp-content/uploads/2023/08/DitroniX.net-Power-Energy-Monitor-Boards-SDK-Overview-scaled.jpg?raw=true)


The GTEM Energy Monitoring board main features:

- ESP32 WROOM 32
    -Wireless and Bluetooth
- ATM90E26 (Energy Monitor)
	- Metering features fully in compliance with the requirements of IEC62052-11, IEC62053-21 and IEC62053-23.  
	- Active Energy LED / Input to ESP32, Reactive Energy LED / Input to ESP32
- 24C64 EEPROM
- OLED I2C Connector
- Current Clamp Input
	- Example YHDC SCT-013-000
- AC Low Voltage Input
	- Power safely derived from a SELV / Wall AC/AC Power Supply
	- Examples GreenBrook DAT01A or TLC TC TR7
	- On-board 3V3 DC Power Supply
- Arduino D1 Flashing and Programming Compatibility
- OPTO Input
	- Meter Pulse Opto Reader
- On Board NTC (Temperature)
- Reset Button
- User GPIO
- User Programmable Button
- RGB and Power LEDs
- PCB designed to fit into an BMC enclosure
	- Also allows for the display to be included, or not.
	- Size 65mm x 53m
    
![Display-Type-B](https://ditronix.net/wp-content/uploads/2023/01/GTEM-ESP32-ATM90E26-Enery-Monitor-Connections.jpg?raw=true)    

Remember!
- Our SDKs are WeMos D1 Mini flashing compatible
- Set the BOARD to ESP32, 'WEMOS D1 MINI ESP32' DEV Module (or similar).
- You can also set the BAUD rate to 921600 to speed up flashing.
- The SDK does NOT need external power to flash.  It will take Power from the USB 5V.

***You will need to provide external 12V AC for power up of the Energy Monitor functions.*
*You will need to provide a CT Current Clamp.  Ideally YHDC SCT-013-000***

All test code is OPEN SOURCE and although is is not intended for real world use, it may be freely used, or modified as needed.  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

See Example Code https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/tree/main/Code/


## Purchase

Check the DitroniX website for GTEM boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

81-2023 | ditronix.net

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
