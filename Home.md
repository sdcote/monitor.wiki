A `Monitor` is a loader of data `Collectors`. Collectors are responsible for obtaining data from some _context_. A context can be a device or an operating environment. The context is the entity being monitored.

Collectors fall into two categories:

1. `Probes` - Run intermittently and retrieve data from some external context.
1. `Sensors` - Run continually and generate data based on their context (i.e. environment).

All collectors store data in a `CollectorCache` which contains data samples, events, alerts and data essential to the operation of the collector itself.

A monitor can be used to monitor systems in support of Service Level Management. It is also possible to employ a monitor as a head-end system to a collection of devices. In this case, a specialization of a sensor known as a `Mediator` can be used to send data to external contexts. Mediators run continually and establish two-way communications with (usually) external contexts mediating the data model and protocols between the monitoring / management system and the context.