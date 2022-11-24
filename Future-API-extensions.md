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






