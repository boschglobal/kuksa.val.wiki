In a car, we will have at least two "classes" of signals: Continuous signals (e.g. Vehicle Speed) and "Events" (is a door opened or closed).

Currently this difference is not reflected in VSS or KUKSA. Does it make sense to introduce this distinction somewhere, and if so where?

Todo: Maybe needs use cases. What is bad now, that would be better then


It might be part of an VSS (overlay) ("offical" overlay spec? -> would need to be discussed with VSS. Their question would be: Benefits? And can it be decided for all points ), but where is it relevant for the system
 - does databroker need to know (because it might handle this differently when interacting with clients)
 - do feeders need to know?

Also important here may be the fact, that inside a car on busses  "event" type signals are often not represented as events. 

Example  Door state on CAN:
Likely there is a continuous signal on CAN every 20 ms or so, telling you the state of each door (closed, ajar, opening, locked,....)
Currently we would just feed it like Speed. 
On pattern might also be, that databroker does not care, but the feeder (e.g. a flag in DBC feeder mapping) gets more intelligent, and just updates changes. (which may conflict with the aliveness idea in Future API... If you do not know when/how often to expect an update)


