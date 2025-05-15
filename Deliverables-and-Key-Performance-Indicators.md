# Key Performance Indicators

| KPI | Description | Success Metric |
|-----|-------------|----------------|
| 1. Mood Function Based on Sensor Fusion | Sensor readings (temperature, light, acceleration) are interpreted using a Kalman filter to stabilize mood. | Pet reacts gradually and predictably to changes in environment, with no erratic changes. |
| 2. Auditory Feedback via Speaker System | Pet nodes produce configurable background music or pet sounds aligned with mood state. | Music tone changes with mood; users can configure sound themes. |
| 3. Physical Interaction using Screen Rotation | Accelerometer detects orientation changes, triggering pet reactions (e.g., vomiting animation). | Device rotation reliably triggers state changes and animations. |
| 4. Inter-Pet Communication via Wireless Networking | Bluetooth GATT used for peer-to-peer mood and avatar sharing. | Pets synchronize mood and visuals when within range. |
| 5. Pet Journal: GUI Dashboard | Dashboard logs pet environmental history, mood, and interactions. | Real-time updates with user-friendly visualization of logs and behaviors. |

# Technologies used
- Sensors: Temperature, Light, Accelerometer
- Actuators: Speaker (audio feedback), Display (sprite/avatar rendering)
- Wireless Communication: Bluetooth GATT (peer-to-peer data sharing)
- Algorithm: Kalman Filter for mood smoothing, Data Fusion
- Dashboard: PC/Mobile-based GUI for data visualization