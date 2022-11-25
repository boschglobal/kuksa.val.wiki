While the current API supports solid support for getting/setting and subscribing. There may be some extensions to increase system performance or capabilities

# Streaming API for setting datapoints

Currently we have a set RPC, e.g. individual calls for each set, specifying what is to be set to which value. Especially feeders usually continously set the same (set of) VSS datapoints.
Having a streaming API/GRPC streams for this might give us some efficiency gains in terms of CPU usage/achievable throughput


# "Control plane", more fine grained feeder control
With current API databroker is "dumb"/oblivious wrt to requirements by applications or feeder capabilites: Applications can just get/set whatever they want. We should always support this mode of operation (easy to implement), but with something of a "control plane" we could get additional features/efficiency gains

## Aliveness/Availability
If a feeder where able to tell databroker how often a value will be updated, this information can be used by databroker to ascertain whether a certain signal is "alive", which in turn can be used to inform consumers. Similarly even being able to communicate the intent of "feeding" a value (not the same as registereing a datapoint), could be used to trac "availability" of a signal

## Sample rate control
Especially for continuous signals, consumers might not need the highest available frequency, i.e. maybe speed is updated 100 times per second, but a an consumer only needs it 1 per second. If a consumer can communicate this wish, there are several options for improvement
 - databroker might only npotify the app at most/exactly 1 time per second. The signal might still be fed at a high resolution, but the consumer does not need to invest the processing power to digest each value
 - with a feeder control plane, a feeder might be instructed which is the highest needed frequency, and it might choose to adapt
When downsampling in dataroker or in the feeders, an open question is, which strategy to use, simple ones would be just dropping some signals or alternatively doing a (moving)average.


# Design proposal
Most, if not all, of the improvements listed above can be gained by introducing a bidirectional streaming API for Providers&trade; as proposed below.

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

## Design choices

#### Actuators
VSS defines three types of signals:
* Attribute
* Sensor
* Actuator

An actuator acts as both something you can actuate and something providing values (a sensor).
It's not even necessarily the same component providing the implementation of these separate concerns.
Therefore, the current proposal is that VSS actuators push `Actuator(path)` to the server in
order to receive `ActuateCommand`s, and push `Sensor(path)` & `SensorData` when they are providing
sensor data.

The alternative would be to duplicate everything in `Sensor` for `Actuator`.


#### TODO
...

## Pros
#### Health check / availability
The server can instantly know if a provider goes offline since there is an open stream to it.
The provider can instantly know if the server goes offline since there is an open stream to it.

#### Sensor availability / liveness
Availability status / liveness is possible to determine for all VSS actuators and sensors.
It's also possible for attributes, but requiring it might make less sense.

Implementors of providers (who probably know more about a specific sensor) can provide the server
with the information it needs to automatically detect unavailable data.

#### Sensor control
Since the server knows which control channel controls which sensor, it can direct a provider
to stop providing data, or provide it at a different rate. This could also be solved by having
providers implement a GRPC service, and telling the server where to find this (and connect to it).
Having a bidirection stream avoids the need for that.

#### Footprint & performance
Having an open stream is less taxing on the CPU than making a lot of unary RPC calls.
This will (based on workstation perf tests) result in massive throughput and/or CPU
load performance gains. Benchmarks to be added.

If the time between calls is "longer" (and the non-performance related benefits don't apply),
this probably wont matter and could lead to lower memory consumption if used in place of an open stream.

## Cons
Implementing a bidirectional streaming interface is harder than implementing unary RPC calls.
(the resulting libraries would not be more complicated for end users though)

## Showcase
The full `.proto` specification for this proposal can be found [here](https://github.com/boschglobal/kuksa.val/blob/feature/provider_api/kuksa_databroker/proto/sdv/databroker/v1/provider.proto).

In the same branch there is a working prototype of a [client](https://github.com/boschglobal/kuksa.val/blob/feature/provider_api/python/provider/provider.py) and [server](https://github.com/boschglobal/kuksa.val/blob/feature/provider_api/python/provider/provider_endpoint.py) showcasing its usage.

For example:
* Rate control
* Start / Stop
* Availability detection of providers
* Availability detection of servers

It also showcases that it's possible to wrap the GRPC interface in a simple library for users, i.e.
```python
    provider = Provider()
    provider.start()
    for speed in read_current_speed():
        provider.set("Vehicle.Speed", speed)

    provider.stop()

```
