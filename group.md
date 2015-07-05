planned, only partly implemented yet:

> signal _host_ **[[group]]**  
> signal _host_ **[[group]]** _name_  
> signal _host_ **[[group]]** _name_ **=**  
> signal _host_ **[[group]]** _name_ **=** _host_  
> signal _host_ **[[group]]** _name_ **=** _host1 host2 host3 ..._  
> signal _host_ **[[group]]** _name_ **+=** _host_  
> signal _host_ **[[group]]** _name_ **+=** _host1 host2 host3 ..._  
> signal _host_ **[[group]]** _name_ **-=** _host_  
> signal _host_ **[[group]]** _name_ **member** _host_  

Manage named host groups, such as "all", "lan" or "webservers".

Names can be used instead of "host", in the form of _@group_, to signal service requests to a set of hosts. 

Resulting commands look like:

> signal _@group_ _service_ _args_

**member** tests whether _host_ is member of _group_, and returns the result by prints 0 (no) or 1 (yes).  
Multiple hosts to test against will eventually be allowed.  
Resulting output is expected to look like:  

    0 host1 group
    1 host2 group
    1 host3 group

**-=** removed all occurances of _member_ from _group_, if listed there more than once.  

The thought of introducing an additional way to specify a group came up:

> signal _:group_ _service_ _args_

could change how a request is sent to group members:  
Iteratively, but stopping once a group member has accepted the request (instead of multicasting the request to all group members).  
One could use this when a service should be executed once only, while some hosts of that group may fail to do so.
