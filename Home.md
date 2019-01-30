# Project Design


## Components
[Panel](Panel)
### Service to talk to the sensors
- Discover device
- Set up if necessary (for on-demand messages)
- Request state (or listen for on-demand messages)
- send commands (door chime and alarm)

### Service to talk to the console
- Listen for status requests and respond
- Listen for commands (arm/disarm) and respond (Ok/Error)
- Listen for change config commands and respond

### State management
States:
- Disarmed - system is at rest and nothing is monitored
- Armed
  - system is observing specified sensors and will trigger warning if sensors tripped
  - will be passed a list of which sensors to observe (for away/stay)
- Warning - Constant beep alerting that the alarm has been tripped and will sound in 30 seconds
- Alarm - Siren is going

State Diagram: 

[[/resources/state_diagram.png|State Diagram]]

## Configuration Options
User Facing:
- Door Chime
- Warning duration
- Warning beep
- Sensor Names

Server Only:
- Sensor IP