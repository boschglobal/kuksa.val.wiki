This page gives guidelines on how to refer to components in KUKSA.val.

# Intentions

* Free Text - Preferred name in pictures, presentations, documentations       |
* Preferred Short name - Preferred name for directories, Docker images, Python packages, ...
* Exceptions - Cases where "Preferred Short name" cannot be used, and what is then the preferred alternative!

# Guidelines 

|                  | Free Text                      | Preferred Short name | Exceptions/Comments                                                                                  | Current Repository                                                   | Potential future Repo under eclipse-kuksa                         |
|------------------|--------------------------------|----------------------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------|
| Databroker       | KUKSA.val Databroker           | databroker           |                                                                                                      | https://github.com/eclipse/kuksa.val                                 | kuksa-databroker                                                  |
| KUKSA.val Server | KUKSA.val Server               | kuksa-server         |                                                                                                      | https://github.com/eclipse/kuksa.val                                 | archived old location?                                            |
| KUKSA.val Client | KUKSA.val Client               | kuksa-client         | split cli and lib? Do we need to add "python" somehwere, i.e. when we later maybe have RUST, Go, etc | https://github.com/eclipse/kuksa.val                                 | kuksa-client (the lib, if we  split out the CLI may be kuksa-cli) |
| CAN Feeder       | KUKSA.val DBC Feeder           | dbc2val              | maybe specific name depends on terminology discussion                                                | https://github.com/eclipse/kuksa.val.feeders/tree/main/dbc2val       | kuksa-can-provider or kuksa-provider-can                          |
| GPS Feeder       | KUKSA.val GPS Feeder           | gps                  |                                                                                                      |                                                                      | kuksa-gps-provider                                                |
| SOME/IP Feeder   | KUKSA.val SOME/IP Feeder       | someip2val-vsomeip   |                                                                                                      |                                                                      |                                                                   |
| Seat Service     | KUKSA.val Example Seat Service | oci_vservice-seat?   |                                                                                                      | https://github.com/eclipse/kuksa.val.services/tree/main/seat_service |                                                                   |
| HVAC Service     | KUKSA.val Example HVAC Service | oci_vservice-hvac?   |                                                                                                      | https://github.com/eclipse/kuksa.val.services/tree/main/hvac_service |                                                                   |
| Shared actions   |                                |                      |                                                                                                      | N/A                                                                  | kuksa-actions                                                     |


### History and comments
"Historically", when the Eclipse KUKSA project was started with the scope of "Connected in-vehicle ecosystem", the components where rather domains, and as such their was kuksa.in-vehicle, kuksa.apps, kuksa.ide, kuksa.cloud and later kuksa.appstore. Several things since 2017
 - Generally in writing we went to capitalize KUKSA, as it is in the logo (the trademark, "Wort/Bildmarke" may also say that, but actually not sure)
 - We gained .hardware as project wie spun out .val, whoch was only part of kuksa.in-vehicle before, that also included parts from kuksa.apps, that whose descendents are not part of .services and .val.feeders, which are solely related to val.services
 - We have since offcially retired the in-vehicle, .apps, .ide, and appstore

### Way forward
Like the table above ^^. Might make sense to write down how we should call our components. 
An issue needed adressing is, do we need to keep the ".val" as in  KUKSA.(subproject)val (component)databroker, is KUKSA databroker really fine. Currently I (unconsciously) kept the .val around because I can use it to refer to databroker and val-server when I mean either, but hopefully that situation is rectified soon. Example FOSDEM 2023: For "newbies" it didn't matter but as this time I basically focussed on databroker alone slide.wise, and there were some people in audience who seemed to have touched val.server before, so there where questions in the break. So currently I use .val as some sort of glue.