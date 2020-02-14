Currently services have the following attributes

* name
* binding
* egressRouter
* endpointAddress

To be able to support failover and HA capable services, we need to be able to support services with multiple endpoints. To support all of the use cases, we could split out the endpoint information into a separate structure.

Service would just retain

* name

There would be a new structure, name TBD (endpoint, terminator, egressPoint), which would have the following attributes

* id and/or name?
* priority
* binding
* egressRouter
* endpointAddress

When a new session is established the controller would pick an endpoint from all endpoints which had the highest priority. 

For SDK applications which are binding, these entries would get created/removed dynamically. The binding would allow setting the priority. The priority could also be specified as -1, which would set the priority to one lower than the currently lowest priority. 

So to model different scenarios - 

HA - many endpoints with the same priority
Main/backups - N endpoints with priority 0, 1, etc...
Rolling failover - N endpoints, each one grabs the next lowest priority as they bind, so that we don't fail back when servers come back up

We could also store these entries associated to router and then dynamically add/remove them to/from the services as the router goes online/offline