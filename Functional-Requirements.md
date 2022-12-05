Because this is not a system intended to be used for real, the functional requirements are only described very briefly here.

# Mobile Terminal Requirements

- The mobile terminal shall always be associated with exactly one resource.
- The mobile terminal shall be able to receive alerts.
  - The mobile terminal shall show the relevant alert information on the screen.
  - The mobile terminal shall notify its users with an audible alert signal that plays until the alert is acknowledged or a configurable timeout occurs.
- The mobile terminal shall notify its users whenever it loses or regains connection to the server.
- A user of the mobile terminal shall be able to acknowledge a received alert.
- A user of the mobile terminal shall be able to browse past alerts and delete them.
- A user of the mobile terminal shall be able to change the resource's staffing.
- A user of the mobile terminal shall be able to change the resource's state.
- The mobile terminal shall show the resource status at all times.
- The mobile terminal shall send its geographical location to the server with a configurable interval whenever its state requires live position updates.
- Once installed, the mobile terminal shall not require any kind of user interaction in order to start up properly.

# Dispatcher Workstation Requirements

- The dispatcher shall be able to create new incidents.
- The dispatcher shall be able to create new assignments.
- The dispatcher shall be able to dispatch resources to assignments.
- The dispatcher shall be able to see whether a resource has acknowledged an alert or not.
- The dispatcher shall be notified if an alert cannot be delivered to an alert recipient.
- The dispatcher shall be able to change the state of resources.
- The dispatcher shall be able to close assignments.
- The dispatcher shall be able to close incidents.
- The dispatcher shall be able to use open data from the National Land Survey of Finland to find the location of an incident.
- The dispatcher shall be able to see and filter all ongoing incidents, resources and stations on a map.
- The dispatcher shall be able to see and filter all ongoing incidents, assignments, resources and stations in grids.
- The dispatcher shall be able to enter, update and remove bulletins on a bulletin board visible to all the other dispatchers.

# Runboard Requirements

- The runboard shall always be associated with one ore more resources.
- The runboard shall be able to receive alerts.
  - The runboard shall show the relevant alert information on the screen.
  - The runboard shall notify its users with an audible alert signal.
  - The runboard shall notify its users with flashing lights, if applicable.
  - The runboard shall read the relevant alert information out loud using a voice synthesiser, if applicable.
- The runboard shall notify its users whenever it loses or regains connection to the server.
- The runboard shall be able to display multiple alerts at the same time.
- The runboard shall automatically discard received alerts after a configurable amount of time.
- When there are no active alerts, the runboard shall show the current date and time.
- Once installed, the runboard shall not require any kind of user interaction, even after restart.

# SMS Gateway Requirements

# SMTP Gateway Requirements

# Administration Requirements
