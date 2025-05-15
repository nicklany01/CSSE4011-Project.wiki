# Basic Overview

Pets 'live' in the Core2. The Core2 is a 'mobile node' hereafter referred to as the 'Pet' or 'pet node'. It collects information about itself, its environment, and the pets in its vicinity.

The 'base node' is a PC GUI application. The GUI can connect to a pet and modify its personality and sync logs.

Communication is done over Bluetooth Low Energy.

# GAP Roles

State 1 - Pet <---> Base
- Pet is GAP peripheral and Base is GAP central.

State 2 - Pet <---> Pet
- When pets come close enough the user is prompted to connect. The first to do so becomes the central.

# GATT Hierarchy
## Pet (Server)
### Pet Personality Service
Service UUID 4A259CE4-4369-4153-AD28-B8D61B4F447A
* 4A259CE4-4770-4153-AD28-B8D61B4F447A - Pet Personality RX - Notify
* 4A259CE4-4771-4153-AD28-B8D61B4F447A - Pet Personality TX - Write

### Pet Exchange Service
Service UUID 4A259CE4-CAFE-4153-AD28-B8D61B4F447A
* 4A259CE4-4772-4153-AD28-B8D61B4F447A - Pet Exchange RX - Notify
* 4A259CE4-4773-4153-AD28-B8D61B4F447A - Pet Exchange TX - Write

## Base (Server)
### Pet WFC
Service UUID 4A259CE4-FEED-4153-AD28-B8D61B4F447A
* 4A259CE4-4774-4153-AD28-B8D61B4F447A - Pet WFC Weather - Read
* 4A259CE4-4775-4153-AD28-B8D61B4F447A - Pet WFC Time - Read
* 4A259CE4-4776-4153-AD28-B8D61B4F447A - Pet WFC Journal - Notify

# Advertising
'Pet' nodes emit a connectable advertisement containing the 128-bit **Pet Personality Service**. Pets build up a collection of other pets in their area based on this ID and the manufacturer ID 0x4369. They also advertise their 1m RSSI.

In the manufacturer data section we may choose to advertise personality aspects yet to be decided.

Once there is a pet within 1m RSSI of each other they will offer to connect. The first to initiate becomes the GAP central and GATT client.
