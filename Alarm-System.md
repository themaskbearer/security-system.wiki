# Design

### Service to talk to the sensors
- Discover device
- Set up if necessary (for on-demand messages)
- Request state (or listen for on-demand messages)
- send commands (door chime and alarm)

## State Machine
- State machine will be event driven (no polling)
- Will have a function for processing events
- Will have a function for getting output criteria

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
