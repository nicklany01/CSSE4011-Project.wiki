# Gantt Chart
![gantt chart](https://github.com/user-attachments/assets/c1ff138f-1758-42c4-8878-92f7aabc4ca5)

# Task Descriptions

| Task                         | Description                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------|
| Sensor Integration           | Integrate temperature, light, and accelerometer sensors across the pet node hardware. Ensure reliable data collection for environmental monitoring. |
| BLE Comms Setup (Pet to Base) | Establish BLE communication between pet nodes and the base station for sending status updates and receiving configuration changes. |
| BLE Comms Setup (Pet to Pet)  | Implement peer-to-peer BLE communication between pets, enabling interaction features like personality sharing, visits, and gift exchange. |
| Mood Kalman Filter           | Develop a Kalman filter to smooth sensor data and produce stable, realistic pet mood changes.    |
| Audio (Music and Pet Sounds) | Enable background music and sound effects on the pet node that reflect mood and user interactions. |
| Pet GUI Display on M5Core    | Design and implement the on-device GUI showing pet mood, animations, and state changes based on orientation and sensor input. |
| Journal and Logging System   | Create a logging system to track sensor events, mood changes, and social interactions for syncing and historical viewing. |
| PC GUI                      | Develop a desktop interface to view pet logs, update configurations, and initiate social actions via the base node. |
| System Testing and Debugging | Perform comprehensive system-level testing to verify functionality, identify bugs, and ensure integration across all modules. |
| Report Writing               | Prepare the final written report detailing system design, implementation, testing, and results. |
| Demo Prep                   | Develop and rehearse a demo that highlights the core features, system behavior, and user interaction flow. |

# Role Summaries
Matt will be handling wireless communication and the associated protocols due to prior familiarity and confidence with the subject. This involves defining how communication will be handled in pet-to-pet and pet-to-base communications which occur via Bluetooth. Additionally, Matt will be responsible for creating and handling different scenes, pets, and expressions are displayed and updated on the M5 Core2's. The visual display is an integral part of interpreting sensor input and observing social interactions, so it is considered an integral part of the project.  

Nick will be responsible for making use of the M5 Core2 speakers, playing background music that will play in a loop whenever the device is active. This involves storing information within the M5 Core2 and using this to drive the speakers to output sound distinguishable as music. Being our one true actuator, the performance of this component is key to the success of the project. Nick will also be responsible for creating the Pet Interaction portion of the GUI which will allow users to configure pet parameters and perform social interactions such as visiting friends or sending gifts. This too is important to the project as it ultimately showcases proper use of Bluetooth communication and data muling.  

Cameron has been tasked with handling sensor integration to allow pets to read information on the states of relevant data in the environment. This includes temperature, light, and accelerometer readings which will be used to help inform the pet's current mood. Leading on from this, it is also within Cameron's role to create and fine-tune the Kalman filter algorithm that will be used to emulate a pet's overall mood. As the main use of a non-trivial algorithm and more complex sensor, this is key to the project's success. Cameron will also be responsible for the Pet Journal aspect of the GUI which essentially acts as a community log for the pets, displaying and storing information on the pet's current mood, environment events, and any social interactions. As a non-trivial visualisation of sensor data, this is an important feature required in order for the project to succeed.

All group members all be required to participate in testing, debugging, and report writing for the overall project.