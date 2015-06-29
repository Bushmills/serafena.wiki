planned, only partly implemented yet:

> signal _host_ **[[group]]**  
> signal _host_ **[[group]]** _name_  
> signal _host_ **[[group]]** _name_ **=**    
> signal _host_ **[[group]]** _name_ **=** _host1 host2 host3 ..._

Manage named host groups, such as "all", "lan" or "webservers".

Names can be used instead of "host", possible in the form of _@group_, to signal service requests to a subset of all hosts. 

Resulting command could then look like:

> signal _@group_ _service_ _args_

As storage back-end, [[variable]] service may be ideal.

The thought came up to introduce an additional way to specify a group:

> signal _:group_ _service_ _args_

could change how _service_ is sent to group members:  
Iteratively, but stopping once a group member has accepted the request (instead of multicasting the request to all group members).  
One would use this when a service should be executed once only, while some hosts of that group may fail to do so.
