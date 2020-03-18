# Service Terminators
In order to use a service, the service must have at least one terminator. The terminator is where data sent to the service goes. 

## Current Model
Currently when you define a service you also define the terminator. You must provide:

  * name
      * the service name
  * terminating router 
      * at which router the data will exit the fabric
  * binding 
      * tells the terminating router which pluggable component (xgress) should interpret the terminator address to reach the service and set up a bidirectional flow of data between the client and the service
  * terminator address 
      * tells the component where to reach the service. Could be a net address or some internal lookup mechanism to allow it shuttle data in-process to an already connected SDK client.

Let's examine how this works for a few different use cases:

  * service hosted by a single, static terminator
      * Works well, as this use case maps directly to the data model
  * service hosted by a single SDK application
      * Works, but has some downside because the SDK terminator can bind and unbind. When the SDK application has not bound the service, values must be provided but they must be garbage values.
  * service hosted by multiple terminator (static or dynamic)
      * Use case is not supported by the model

# Proposed Model
The goal is to better support SDK terminator, which can come and go, as well as multiple terminator. If there are multiple terminators, a given session will only use a single terminator. The goal is not to support multiplexing data from a single session across multiple terminators. 

The terminator data will be separated from the service model. When creating a service, a user will supply:

  * name
  * terminatorStrategy

The terminator strategy will determine which terminator is picked (if there are multiple) for a given session. The strategy may implement HA fail-over, horizontal scale load balancing or some other pattern.

There will be a new terminator entity, associated with service. So you can add any number of terminators to a service. Each terminator will have the following properties:

  * id
  * service
  * router
  * binding
  * address
  * create date
  * strategyInput (TBD)

The create date can be used by strategies to help in selection algorithms. 

NOTE: strategyInputs are not yet implemented, and the design may change

Similarly the strategy input can be nil or may be an arbitrary complex data structure which can be used by strategies. Examples of strategy input could be priority or weight. 

## Example
### Creating a service with a single static terminator.

```
# single would be a strategy that only allows a single terminator
ziti edge controller create service postgresql single 

 # no strategy inputs provided
ziti edge controller add terminator postgresql router2 tcp:localhost:5432
```

### Creating a service with a single dynamic terminator.

```
# single would be a strategy that only allows a single terminator
ziti edge controller create service postgresql single 
```
No terminator would be created manually. When the SDK application binds, the terminator will be created dynamically. When the SDK application unbinds, the terminator will be removed.

### Creating a load-balancing service with a multiple terminators.

```
# hs-random would be a strategy that load balances across all terminators using random selection
ziti edge controller create service postgresql hs-random

# no strategy inputs provided
ziti edge controller add terminator postgresql router2 tcp:localhost:5432

# no strategy inputs provided
ziti edge controller add terminator postgresql router3 tcp:localhost:5432
```

SDK hosted applications could join the terminator pool as well.

### Creating a service with active-passive failover

```
# ha-priority would be a strategy that uses the terminator with the lowest priority
ziti edge controller create service postgresql ha-priority

# setting the strategy input to 0, which is interpreted as a priority. This would the primary
ziti edge controller add service-terminator postgresql router2 tcp:localhost:5432 --strategy-input 0

# setting the strategy input to 1, which is interpreted as a priority. This would the backup
ziti edge controller add service-terminator postgresql router3 tcp:localhost:5432 --strategy-input 1
```

SDK hosted applications could join the terminator pool as well, and would have a way to specify strategy inputs on bind.