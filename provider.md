> signal _host_ **[[provider]]** _service_  
> signal _host_ **[[provider]]** _service1 service2 service3 ..._  

Removal candidates - meant to make it unnecessary to know a servicebroker to query directly, but since introduction of intrinsic groups,  signal @signalbroker ...  achieves the same, just a bit quicker.

services with identical name will still be available on signalbroker, for the query

> signal **@signalbroker** **[[provider]]** _service_
