# Expected Behavior

* The system would remain "on" 24x7. Turning it off may result in it being left off.
* The system will minimize power consumption and network connectivity.
* The system will support user selected operational states of "operating" and "parked".
* The system will support system defined motion states of "moving" and "stationary".
* The system will support shared security states of "secure", "attended", "monitored", "endangered", "compromised".
* The system will support physical alarm states of "off", "warning", "alarm".
* The system will communicate issues to the user with "notifications" and "alerts" via SMS, email and voice.

1. . User approaches the vehicle and comes within Bluetooth range.
The secure state moved from "suspect" to "attended".

2. The user uses bluetooth or identity RFID and PIN pad to start "operating" the vehicle.
The system enters the "secure" state.

3. If bluetooth or ID RFID connectivity is lost, the system will revert to "monitored".

4. While "secure" telemetry is collected and transmitted, no alerts or alarms will be generated.

5. If the vehicle detects a significant change from a sensor, it will become "endangered".

6. When endangered, the system will generate a physical "warning" and send a "notification".

7. If the vehicle is deemed "compromised" it will go into an "alarm" state and send an "alert".

8. If the cloud-based system doesn't receive updates from the vehicle, it will enter "endangered" and send a "notification".
It is expected the user would attempt to verify the security of the vehicle and its connectivity.

9. If updates haven't been received for an excessive time, and the user has not accepted the outage, the system will move to "compromised".
This will trigger physical "alarms" and communication of "alerts".

10. Location based RFID or geolocation can be used to adjust the states.
A location based RFID mounting at the home parking spot can auto-set the security policy.
GPS location can be used to define preset security profiles for work, stores and restaurants commonly visited.

11. Security profiles can be predefined and then set through web, bluetooth or touchscreen.

