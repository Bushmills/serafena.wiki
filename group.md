planned, only partly implemented yet:

> signal _host_ **[[group]]**  
> signal _host_ **[[group]]** _name_  
> signal _host_ **[[group]]** _name_ **=**    
> signal _host_ **[[group]]** _name_ **=** _host1 host2 host3 ..._

Manage named host groups, such as "all", "lan" or "webservers".

Names can be used instead of "host", possible in the form of @group, to signal service requests to a subset of all hosts. 

Resulting command could then look like:

    signal @webservers status

As storage back-end, [[variable]] service may be ideal.
