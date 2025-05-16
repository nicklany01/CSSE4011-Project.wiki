# Overview
Lucina-Sienna is a modular game. Permutations of the game modules come together to form a 'scene'. For example, current weather, current location, sensor readings, held items, presence of friends, etc. come together to form a scene, and any of those components can be modified to change the game without affecting the others.

These features all combine to influence the pet's mood which changes its sprite.

# Moods
The factors in the scene combine with the pet's personality to create its mood. The moods implemented are:
* Neutral
* Happy
* Sad
* Angry
* Sleepy

Moods are denoted by a sprite change on the character to reflect its feelings.

![](https://hoff.industries/images/sienna.jpg)

# Locations
There are 5 locations in the game where the pet can hang out. They are:
* Meadow
* Forest
* Beach
* City
* Shop

Since the Core2 has 16MB of flash some nice 320x240 backdrops can be included for all of these pretty comfortably.

## Day/Night Cycle
With plenty of flash to spare, 'night' variants of the locations can be easily included. Adding a day/night cycle allows different mood changes in the pet such as it getting sleepy.

# Interactions

# Journal
The pet keeps a journal about its day. The existing journal events are defined as:

`
typedef enum {

    /* === STATE BASED === */
    JOURNAL_EVT_WAKE, // woke up
    JOURNAL_EVT_SLEEP, // fell asleep

    /* === SENSOR BASED === */
    JOURNAL_EVT_SHAKE, // got shook
    JOURNAL_EVT_HOT, // got hot
    JOURNAL_EVT_COLD, // got cold

    /* === ITEM BASED === */
    JOURNAL_EVT_EAT, // ate something
    JOURNAL_EVT_DRINK, // drank something

    /* === LOCATION BASED === */
    JOURNAL_EVT_BEACH, // went to the beach
    JOURNAL_EVT_MEADOW, // went to the meadow
    JOURNAL_EVT_FOREST, // went to the forest
    JOURNAL_EVT_CITY, // went to the city
    JOURNAL_EVT_SHOP, // went to the shop

    /* === COMMS BASED === */
    JOURNAL_EVT_VISIT, // visited someone
    JOURNAL_EVT_PROX_FRIEND, // came near friend
    JOURNAL_EVT_PROX_ENEMY, // came near enemy
} journal_event_e;
`

Journals can be synced between pets when they connect so the users can view information about the other's pet. They can also be sunk? to a base node.