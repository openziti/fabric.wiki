# Service Endpoints
In order to use a service, the service must have at least one endpoint. The endpoint is where data sent to the service goes. 

## Current Model
Currently when you define a service you also define the endpoint. You must provide:

  * name
      * the service name
  * terminating router 
      * at which router the data will exit the fabric
  * binding 
      * tells the terminating router which pluggable component (xgress) should interpret the endpoint address to reach the service and set up a bidirectional flow of data between the client and the service
  * endpoint address 
      * tells the component where to reach the service. Could be a net address or some internal lookup mechanism to allow it shuttle data in-process to an already connected SDK client.

Let's examine how this works for a few different use cases:

  * service hosted by a single, static endpoint
      * Works well, as this use case maps directly to the data model
  * service hosted by a single SDK application
      * Works, but has some downside because the SDK endpoint can bind and unbind. When the SDK application has not bound the service, values must be provided but they must garbage values.
  * service hosted by multiple endpoints (static or dynamic)
      * Use case is not supported by the model

# Proposed Model
The goal is to better support SDK endpoints, which can come and go, as well as multiple endpoints. If there are multiple endpoints, a given session will only use a single endpoint. The goal is not to support multiplexing data from a single session across multiple endpoints. 

The endpoint data will be separated from the service model. When creating a service, a user will supply:

  * name
  * endpointStrategy

The endpoint strategy will determine which endpoint is picked (if there are multiple) for a given session. The strategy may implement HA fail-over, horizontal scale load balancing or some other pattern.

There will be a new endpoint entity, associated with service. So you can add any number of endpoints to a service. Each endpoint will have the following properties:

  * id
  * binding
  * terminating router
  * endpoint address
  * create date
  * strategyInput

The create date can be used by strategies to help in selection algorithms. Similarly the strategy input can be nil or may be an arbitrary complex data structure which can be used by strategies. Examples of strategy input could be priority or weight. 

## Example
### Creating a service with a single static endpoint.

```
# single would be a strategy that only allows a single endpoint
ziti edge controller create service postgresql single 

 # no strategy inputs provided
ziti edge controller add service-endpoint postgresql router2 tcp:localhost:5432
```

### Creating a service with a single dynamic endpoint.

```
# single would be a strategy that only allows a single endpoint
ziti edge controller create service postgresql single 
```
No endpoint would be created manually. When the SDK application binds, the endpoint will be created dynamically. When the SDK application unbinds, the endpoint will be removed.

### Creating a load-balancing service with a multiple endpoints.

```
# hs-random would be a strategy that load balances across all endpoints using random selection
ziti edge controller create service postgresql hs-random

# no strategy inputs provided
ziti edge controller add service-endpoint postgresql router2 tcp:localhost:5432

# no strategy inputs provided
ziti edge controller add service-endpoint postgresql router3 tcp:localhost:5432
```

SDK hosted applications could join the endpoint pool as well.

### Creating a service with active-passive failover

```
# ha-priority would be a strategy that uses the endpoint with the lowest priority
ziti edge controller create service postgresql ha-priority

# setting the strategy input to 0, which is interpreted as a priority. This would the primary
ziti edge controller add service-endpoint postgresql router2 tcp:localhost:5432 --strategy-input 0

# setting the strategy input to 1, which is interpreted as a priority. This would the backup
ziti edge controller add service-endpoint postgresql router3 tcp:localhost:5432 --strategy-input 1
```

SDK hosted applications could join the endpoint pool as well, and would have a way to specify strategy inputs on bind.