# System Overview
The following diagram gives a high-level overview of the system architecture and the flow of data between key nodes.  
Using a mix of Bluetooth and wired (serial) communication, pet characteristics, status, and events can be conveyed
between the PC, central base node, and individual pet nodes.  

<img src="https://github.com/user-attachments/assets/16d40ac8-5966-406a-9509-2feefab2da0d" alt="System Block Diagram" width="600">  

As seen from above, each pet node is responsible for collecting environment data via a variety of inputs. Because no one board as all the actuators and sensors required in order to singularly act as the pet node, this requires data to be shared across Bluetooth to the M5 Core2 (which acts as the central pet data processing point) where this is then collated, filtered, and processed. Due to the availability of the required sensors, the Disco and Thunderboard will be used in addition to the M5 Core2 in order to act as the pet node. Inter-pet communication also happens via Bluetooth and is required in order to determine one pet's proximity to another as well as correctly sync or pass along social interactions such as gift-giving or visits.  

The base node communicates two-way with both the pet nodes and PC. When communicating with the pet nodes, it can receive updates about pet statuses and events via Bluetooth referred to as 'pet journal entries' as well as send updated pet configurations or social interactions to the intended node.  

The PC acts as an interface point where users can view pet statuses, update pet characteristics, perform social actions, and view pet journals. This information is communicated with the base node through JSON outputs over serial.

# System Integration
## Pet node
### Sensors, Actuators, and Components
| Board                 | Component        | Data Required        | Integration        | 
| --------------------- | ---------------- | -------------------- | ------------------ |
| M5 Core2              | IPS LCD Screen   | Bitmaps of the pet images (including mood states) and backgrounds | Dedicated pet and backgrounds preloaded with pet visits stream over Bluetooth |
|                       | Speaker          | Frequency data for background music | Preloaded onto devices |
|                       | RTC              | Current formatted time (YYYY-MM-DD HH:mm:ss) | Used in order to log pet journal entries and timestamp Bluetooth communications |
| Disco B-L475E-IOT01A  | Temperature sensor | Reads the ambient temperature of the surrounding environment in degrees Celsius | This sensor is available onboard and so the data will be read here and then sent across to a pet node's corresponding M5 Core2 via Bluetooth. Based on a pet's characteristics, this will impact a pet's mood as well as determine if a pet is 'hot', 'cold', or 'normal' |
|                       | Accelerometer      | The x, y, and z axis acceleration data | Available onboard and will be transferred to the corresponding M5 Core2 via Bluetooth. The data must allow device orientation to be determined as well as whether it is being shaken as this can make a pet 'nauseous' |
| Thunderboard SLTB004A | Light sensor       | Ambient light intensity of the environment in lux | Available onboard with data then being sent across to the M5 Core2 for processing. Light intensity determines whether a pet experiences 'nighttime' or 'daytime' |

### Algorithms
The pet node, specifically the M5 Core2, will make use of weighted data fusion by using a Kalman filter to both prevent erratic changes in a pet's mood as well as control what environmental changes more quickly impact it. The Kalman filter will take in data from a temperature sensor, accelerometer, and RSSI values from nearby pets which will help determine whether the pet is 'upset', 'normal', or 'happy'.

Other trivial algorithms will be used to animate a pet's immediate reaction to stimuli such as temperature ('hot', 'cold', or 'normal'), motion ('nauseous' or 'normal'), and light ('nighttime' or 'daytime').

### Communication
Any pet node communication will occur via Bluetooth using specific protocols for pet-to-pet or pet-to-base. This is because the information that pet's exchange between each other and the base node vary in how the received information must be handled. See [Wireless Communication](https://github.com/nicklany01/CSSE4011-Project/wiki/Wireless-Communication) for more details.

## Base node
### Communication
Like the pet nodes, the base node will need to be able to send and receive information via Bluetooth in order to communicate with each pet node. Essentially, it will act as a relay point between changes in the configuration data from the GUI for a specific pet or updates in events in status of a pet with its journal. Any information coming from pet nodes will be received over Bluetooth with this information either being passed on to another pet via Bluetooth or to the PC via JSON formatted output to the serial. Information coming from the PC will likewise occur over serial using JSON in order to communicate any configuration changes to the pet node.

## PC
The PC will act as a central control point for updating pet configurations and characteristics as well as viewing events and status changes of any pet in the network. These actions will be performed through a dedicated GUI created in Python.

### Pet Configuration
This aspect of the GUI will be used to select and edit the configurations of any specific pet. It will allow characteristics such as favourite food, favourite temperature, favourite location, background, and pet type to be configured. Once these changes are saved, the updated configuration is sent over serial to the base node in order to be communicated with the pet.

### Pet journal
The pet journal will allow a user to access a log of updates in a pet's mood, events, friendships, and social interactions. Each pet will have their own dedicated journal which records this information, essentially providing a live view of the network state and any detected interactions.

# DIKW Pyramid abstraction
<img src="https://github.com/user-attachments/assets/b3fa9968-547a-475b-923b-fdb74419c577" alt="DIKW Pyramid" width="400">  

## Data
The raw data used in this project is sourced from a variety of different sensors and receivers: a light sensor, temperature sensor, accelerometer, and BLE (radio wave receiver). In using this variety of sensors and receivers, the following data is collected for use: 
- Lux value
- Temperature in Celsius
- The x, y, and z axis acceleration values
- BLE transmission data including signal strength and packets

## Information
Once the raw data is processed, more meaningful information is then produced from each of the raw inputs about the environment the pet node is currently in, being:
- Light intensity level: This translates the continuous lux value into the discrete categories of ‘dark’, ‘normal’, and ‘bright’
- Temperature level: The data from temperature sensors is used to categorise whether the environment the pet node is in can be considered ‘hot’, ‘cold’, or ‘normal’
- Motion detection: This can be used to detect the orientation of the pet node (and programmatically update the M5 Core2 display to reflect this) and whether the movement can be considered ‘normal’ or ‘shaken’
- Proximity: By making use of the signal strength from the BLE transmission data, the distance from one pet node to another can be interpreted
- Communication: The packets from the BLE transmission are processed at the program-level to affect the state of the pet node i.e. update display, receive gifts, etc.

## Knowledge
With the now processed information available in the project, this can be synthesised into interpretations of the environment and relationships:
- Pet mood: Through a weighted and processed combination of information from light intensity, temperature level, motion, and inter-pet proximity, the pet node derives and displays its current mood, including ‘upset’, ‘normal’, and ‘happy’
- In addition to affecting the pet’s mood, specific levels from different information also impact how the pet presents itself
  - The light intensity will impact whether the pet display is set to nighttime or daytime mode
  - If the temperature is considered too extreme, the pet may display that it is hot or cold
  - If the motion that the pet experiences is too sudden or violent, the pet may display that it is nauseous
  - If the pet comes within close proximity of a friend or enemy, the pet will act either excitedly or angrily respectively
- Received and processed information over BLE, the pet can see that other pets are close, or show that it has received gifts, etc.

## Wisdom
With the knowledge acquired from the system, the user is given an understanding of a pet’s current emotions, and it is then up to them how they act upon this, ideally working to improve the pet’s mood and behaviours for the future.
The user is given an understanding of the pet’s emotions and can make educated choices on how to improve this, whether it be taking actions such as changing the temperature, ceasing motion, or interacting with other nearby pets.

## Example scenario
The pet is placed within a well-lit, cold environment with another friendly pet nearby and is then rapidly shaken. Once the data is collected and processed via a Kalman filter and data fusion, the program determines that it is daytime for the pet and that the pet is both ‘upset’ and ‘nauseous’ due to the rapid movement do so displays this accordingly. The user can then use this knowledge to take action in improving their pet’s mood by either ceasing the shaking of the device or by moving the pet to a warmer environment. Due to the proximity with another pet, the user also has the option to choose to visit or send a gift to the other pet in order to increase their friendship.  

In summary, the project can be seen to contribute each of the four layers of the DIKW pyramid by collecting raw sensor data, processing and categorising this data into meaningful information, using this information to synthesise a pet’s mood, actions, and social interactions, and allowing a user to apply this knowledge in making decisions on how to best care for their pets and improve their mood or behaviour.