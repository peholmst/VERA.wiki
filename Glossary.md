* **Alert** (*noun*): a notification sent to one or more *resources*, informing them of an *assignment*.
* **Alert acknowledgment**: a response sent by a *resource* in response to an *alert*, indicating that they have received and accepted the *assignment*.
* **Alert recipient**: an addressable device that receives *alerts*. Every dispatchable *resource* should have at least one alert recipient associated with it in order to be able to receive alerts.
* **Assignment**: a task that *resource* has to carry out. It can be responding to an *incident* or something else, such as raising the preparedness level or temporarily relocating to another station. A resource can only have one assignment at time.
* **Assignment priority**: the priority of an *assignment*, which is the same as the *incident priority* (A-D) with an added N-class for assignments that do not involve responding to an incident (such as preparedness transfers between stations). It is also possible for an assignment to have a lower priority than the incident priority, for example for replacement crews that do not have to respond with lights and sirens as there are already enough crews working at the scene.
* **Assignment type**: the type of an *assignment*. This can be the same as the *incident type* if the assignment concerns responding to said incident, but also something else (like temporarily relocating to another station). The assignment type determines whether a resource is immediately available for another (higher priority) assignment or whether an assignment change has to be agreed with the commanding officer.
* **Dispatch** (*verb*): the act of sending out an *alert* to one or more *resources*.
* **Dispatcher**:
* **Dispatcher workstation**:
* **Incident**: an event at a particular geographical location that requires the response of the emergency services.
* **Incident priority**: the priority of an *incident*, ranging from A (highest priority) to D (lowest priority).
* **Incident type**: the type of an *incident*, such as structure fire, motor vehicle accident, trapped person, medical emergency, etc. Incident types consist of a code and a clear text description that includes information about what has happened and also the extent of the incident (there is a difference between a fire in a small shed and a fire in a large industrial hall even though they are both structure fires).
* **Mobile terminal**: an *alert receiver* used by a *resource* to receive and acknowledge *alerts* and send *state*, *staffing* and *location* information.
* **Resource**: personnel and/or materiel that can be mobilised in response to an *incident*. Resources can be units capable of operating independently or just materiel (such as equipment trailers or containers) that require an additional unit to use or operate it.
* **Resource location**: the geographical location (lat, lon) of a *resource*, tracking in almost real time (updated every ~10 seconds or so).
* **Resource staffing**: the size of the crew (fire fighters and officers) of a *resource* at a particular point in time.
* **Resource state**: the state of a *resource*, such as en route, on scene, available, at station, etc.
* **Resource status**: the current *state*, *staffing*, *assignment* (if any) and *location* of a *resource*.
* **Resource type**: the type of a *resource*, such as pumper, tanker, ambulance, command vehicle, vessel, etc.
* **Run board**: an *alert recipient* that is installed in a *station*. When an *alert* is received, sound and light signals are emitted and the alert details are shown on screens (possibly also spoken out by a voice synthesiser).
* **SMS gateway**: an *alert recipient* that forwards the *alert* to a predefined list of phone numbers as an SMS. Each phone number list can be associated with one or more *resources* and whenever any of those resources are alerted, a message it sent. If multiple resources on the same list are alerted at the same time, only one message will be sent.
* **SMTP gateway**: an *alert recipient* that forwards the *alert* to a predefined list of e-mail addresses as an e-mail. Each e-mail list can be associated with one or more *resources* and whenever any of those resources are alerted, a message is sent. If multiple resources on the same list are alerted at the same time, only one message will be sent.
* **Station**: a fixed, physical location where *resources* are quartered when not out on an *assignment* or training exercise. A resource always has exactly one station at a time.
