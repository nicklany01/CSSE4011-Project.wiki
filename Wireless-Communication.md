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

The **Pet Personality (PPY)** service is used for pets to exchange personality and state data such as its sprite, favourite food, preferred temperature, time of day, location, friendship status, etc.

```
typedef struct {

    pex_uuid_t id; // uint32

    sprite_s sprite; // uint8

    main_scenes_e fav_scene; // uint8
    mod_weather_e fav_weather; // uint8
    mod_time_e fav_time; // uint8
    mod_temp_e fav_temp; // uint8

    foods_e fav_food; // uint8
    drinks_e fav_drink; // uint8

    uint16_t weights[PET_ATTR_NEG_MAX]; // uint16 * 9
} pet_personality_pkt_s;
```

A PPY exchange is done on first connection.

![](https://hoff.industries/images/ppy_exchange.png)

It is also used by the base to modify the pet's personality through the configurator.

![](https://hoff.industries/images/ppy_update.png)

### Pet Exchange Service
Service UUID 4A259CE4-CAFE-4153-AD28-B8D61B4F447A
* 4A259CE4-4772-4153-AD28-B8D61B4F447A - Pet Exchange (State) RX - Notify
* 4A259CE4-4773-4153-AD28-B8D61B4F447A - Pet Exchange (State) TX - Write
* 4A259CE4-4773-4153-AD28-B8D61B4F447A - Pet Exchange (Journal) RX - Notify
* 4A259CE4-4774-4153-AD28-B8D61B4F447A - Pet Exchange (Journal) TX - Write

The **Pet Exchange (PEX)** service is used for pets to exchange their journal entries. Visited places, mood changes, external sensor events, etc.

The State characteristic is used for game state like its current mood, scene, weather, time, etc.

```
typedef struct {

    main_scenes_e scene; // uint8
    mod_weather_e scene_weather; // uint8
    mod_mood_e scene_mood; // uint8
    mod_time_e scene_time; // uint8
    mod_temp_e scene_temp; // uint8

    foods_e held_food; // uint8
    drinks_e held_drink; // uint8

} pet_exchange_state_pkt_s;
```

The Journal characteristic is for logged journal events.

```
typedef struct {

    uint16_t time_stamp;
    journal_event_e event; // uint8

} journal_entry_s;

typedef struct {

    journal_entry_s journal[JOURNAL_MAX_ENTRIES];
} pet_exchange_journal_pkt_s;
```

A PEX message is sent on demand if the user intentionally syncs or attempts to view the other pet's journal.

![](https://hoff.industries/images/pex_journal.png)

## Base (Server)
### Pet Wi-Fi Connection
Service UUID 4A259CE4-FEED-4153-AD28-B8D61B4F447A
* 4A259CE4-4775-4153-AD28-B8D61B4F447A - Pet WFC Weather - Read
* 4A259CE4-4776-4153-AD28-B8D61B4F447A - Pet WFC Time - Read
* 4A259CE4-4777-4153-AD28-B8D61B4F447A - Pet WFC Journal - Notify

The **Pet Wi-Fi Connection (WFC)** is used to bridge the Bluetooth Low Energy pet nodes to the world wide web. They can query the current weather (to update their own display), the current time and download the journals of other pets previously synced.

# Advertising
'Pet' nodes emit a connectable advertisement containing the 128-bit **Pet Personality Service**. Pets build up a collection of other pets in their area based on this ID and the manufacturer ID 0x4369. They also advertise their 1m RSSI.

In the manufacturer data section we may choose to advertise personality aspects yet to be decided.

Once there is a pet within 1m RSSI of each other they will offer to connect. The first to initiate becomes the GAP central and GATT client.
