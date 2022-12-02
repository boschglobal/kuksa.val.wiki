While the current API provides comprehensive support for getting, setting and subscribing to both VSS data and metadata, there is room for improvements in terms of features and system efficiency.

# Identified areas of improvement

## Performance / runtime footprint
Providers, especially of sensor data, are often setting values in rapid succession over long periods of time. The current API (`kuksa.val.v1`) uses unary GRPC calls for `Set` operations, which is less efficient in terms of throughput when compared to GRPC streams. It's also more
CPU intensive.

Improvements:
* Higher throughput.
* Reduced CPU load.
* Lower latency (probably, hasn't been measured)

What's needed:
* Introduce a streaming (GRPC) interface for providing sensor data.

## Provider control and provider capabilities

Open questions:
Should the "change type" of a sensor (i.e. CONTINUOUS vs ON_CHANGE) be decided by providers
or in the VSS metadata?
It only makes sense for consumers to request their preferred rate of updates when they are
subscribing to a sensor of type CONTINUOUS. That would be an argument for providing this
information as part of the VSS metadata, so that it doesn't vary between vehicles.

### Control the rate of updates

Users of (continuous) sensor data can have different preferences with regard to how often
they would like to receive updates. E.g. Vehicle.Speed is updated 100 times per second, but
a consumer would only need it 1 time per second. This would introduce uneccessary processing
requirements on the consumer. If this was the only consumer, it would also represent
unnecessary load on the system to constantly send high frequency sensor data when no one
actually needs it.

Currently there is no way for databroker to know how often a provider should provide updates.
There is also no way for clients to instruct databroker of what rate they want. Sensor data is just sent at the rate it is received and providers are just sending sensor data at the rate
they themselves decide.

If a consumer can communicate this wish, there are several options for improvement.

Improvements:
* Reduction in load for consumers by adapting the update rate based on their preferences.
* Reduction in load for for providers by propagating needed update rate.
* Reduction in load for databroker by disabling unneeded providers.

What's needed:
* Introduce a way for clients to tell databroker of their preferred rate of updates.
* Introduce a way for databroker to tell providers of highest needed frequency of sensor
  data to which they can then adapt.

Optionally needed:
* Databroker could potentially downsample the rate of updates to exactly match the
  preference of the consumer. If downsampling is to be done in databroker an open question is what strategy to use. Simple would be to just drop some signals. An alternative could be
  to use a (moving) average.


Other considerations:
Setting the desired rate of update would probably only make sense for sensors of type CONTINUOUS.
Sensors of type ON_CHANGE would always provide updates when the value changes.
It could also make sense to introduce a way to request a momentary value from a provider,
which would be used if a consumer only requests a momentary value (and doesn't subscribe).


### Differentiate between different providers of the same VSS data

Different sensors can provide data that is mapped to the same VSS signal / entry.
This data can be of different resolution and / or quality. For example, an accelerometer
can be used to infer the current speed of a vehicle, but a speedometer would probably
provide a higher quality measurement. In the same way that a consumer could instruct
databroker of a preferred update rate, it could also instruct the databroker of what
accuracy of a sensor it needs.

It's currently possible for multiple providers to set the same VSS entry, but there is no
way for databroker to differentiate between them in any way.

It could make sense to introduce a way for providers to describe themselves in order to
make it possible to differentiate between them with regard to update rates, power consumption, accuracy or quality of their sensor data.

This would give databroker the clients a way to to differentiate (and choose) different
sources of data and make informed decisions based on that.

Improvements:
* Choose between providers based on available update frequency.
* Fallback when sensor information from one sensor isn't available.

What's needed:
* Introduce a way for providers to describe their capabilities and properties of their
  provided sensor data.

Optional improvements:
* Choose between providers based on needed quality / accuracy of sensor.
* Consumers can get extended sensor data information.

Optionally needed:
* Introduce a way for consumers to tell databroker of their needed quality / accuracy
  of VSS signal.


### Data Aliveness/Availability

The VSS signals / datapoints that are accessed through databroker can have a value and a
timestamp. If they have never been set, they will have neither.

There is no way for databroker to know if a value is up to date or not, since it doesn't
have any information with regard to how often it should be updated or a way to determine
if a provider has stopped providing data.

For signals with a fixed update rate (sensors of type CONTINUOUS), it would theoretically
be possible for either clients or the databroker to determine if a signal is up to date,
by keeping track of the time since the last update.

The providers of sensor data would be better suited to know the rate of update, and if
the databroker where provided this information, it could automatically determine if a
sensor hasn't been update within it's expected time window.

For signals that only update based on events (i.e. a door opens), this isn't possible.
Tracking the liveness of these signals would either require the providers to continuously
send the same value even though it hasn't changed, or to have an open connection or
another heartbeat mechanism between databroker and the provider to detect a missing provider.

If there was a way to determine the availability of providers, the databroker could
automatically determine that a signal was stale if it's provider is no longer available.

Improvements:
* Track availability / liveness of a VSS signals.

What's needed:
* Introduce a way to signal that a signal is available / not available (in `kuksa.val.v1`).
* Introduce a way for providers to tell databroker of a signals time to live (TTL).
* Introduce a way for databroker to track availability of providers (and which VSS signals
  they are providing).
* Implement tracking of TTL in databroker to automatically set unavailable status to signals
  that have not been updated in time.


Other considerations:
Attributes probably doesn't need to have aliveness functionality. They would be
unavailable if they have never been set, but since they don't represent a sensor, once
set, it's value should probably continue to be valid indefinitely.


# Exploring a design of a bidirectional streaming API

This represent one way to design an interface that would enable most of the improvements
listed above and provide a clear path forward for introducing more.


## Design choices

In this design, a single bidirection stream is used to provide everything needed by
providers:
`rpc Provide(stream ProviderRequest) returns (stream ProviderResponse);`
 
This combines the control channel and the data channel into one. An alternative
would be to split it into two bidirectional streams, one for control and the other
for data. I'm not sure which makes the most sense.

#### Stream
By having an open stream (at all) between databroker and the provider, both ends
can detect if the other goes away.

Furthermore:

A stream from provider -> databroker:
- Enables higher throughput for sensor data updates and lower CPU usage.

A stream from databroker -> provider:
- Provides a way for databroker to send control commands to this provider.
- Provides a way for databroker to send errors to this provider.

#### Bidirectional stream

A bidirectional stream between Provider <-> databroker
- Provides databroker with a way to associate information sent from the provider
  (e.g. capabilities, which actuators it provides, which sensors etc) with the stream
  it uses to control it.

#### Actuators
VSS defines three types of signals:
* Attribute
* Sensor
* Actuator

An actuator acts as both something you can actuate and something providing values (a sensor).
It's not even necessarily the same component providing the implementation of these separate concerns. With this in mind, a provider providing an VSS actuator would in this design provide
an `Actuator(path)` to the server in order to receive `ActuateCommand`s, and provide
`Sensor(path)` and send `SensorData` when they are providing sensor data.

The alternative would be to duplicate everything in `Sensor` for `Actuator`s.


## Overview
The stream in each direction would consist of different "messages" implemented with `oneof {...}`.

In the direction of *Provider -> Server*, at least three types of "messages" would flow<sup>(2)</sup>:
* `SensorData` containing data streamed by the provider.
* `Sensor` containing sensor information from the provider.
* `Actuator` containing actuator information from the provider.
* `Attribute` containing attribute including the value. <sup>(1)</sup>

In the direction of *Server -> Provider*, at least three types of "messages" would flow:
* `ActuateCommand`, tells actuator to actuate (triggered by someone setting actuator targets).
* `SensorCommand`, controls behaviour of a sensor, i.e.
   "start", "stop", "try to use this update frequency" etc..
* `Error`, an error occurred. One type at the moment. It would probably make sense to
   split it into errors that can occur at any time & errors that are directly caused by
   things the provider provided.

<sup>(1)</sup> It would probably make sense to introduce a separate `Error` in the direction of
    *Provider -> Server*. Currently, the only errors in that direction is `ReadError` as part of the
    sensor data.

<sup>(2)</sup> It's possible that it makes mores sense to provide a separate unary RPC call for setting attributes,
    since attributes (probably) don't update frequently and (probably) wont need availability status etc..

```proto
service VAL {
  ...
  rpc Provide(stream ProviderRequest) returns (stream ProviderResponse);
}

message ProviderRequest {
  oneof provide {
    Sensor sensor = 1;
    Actuator actuator = 2;
    Attribute attribute = 3;
    SensorData sensor_data = 4;
  }
}

message ProviderResponse {
  oneof command {
    ActuateCommand actuator_command = 1;
    SensorCommand sensor_command = 2;
    Error error = 3;
  }
}

...

```

The full `.proto` specification for this proposal can be found [here](https://github.com/boschglobal/kuksa.val/blob/feature/provider_api/kuksa_databroker/proto/sdv/databroker/v1/provider.proto).

In the same branch there is a working prototype of a [client](https://github.com/boschglobal/kuksa.val/blob/feature/provider_api/python/provider/provider.py) and [server](https://github.com/boschglobal/kuksa.val/blob/feature/provider_api/python/provider/provider_endpoint.py) showcasing its usage.

This includes:
* Rate control
* Sending Start / Stop instruction to the provider
* Availability detection of providers
* Availability detection of server

It also showcases that it's possible to wrap this GRPC interface in a simple library for users, i.e.
```python
    provider = Provider()
    provider.start()
    for speed in read_current_speed():
        provider.set("Vehicle.Speed", speed)

    provider.stop()

```
