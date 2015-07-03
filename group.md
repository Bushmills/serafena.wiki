planned, only partly implemented yet:

> signal _host_ **[[group]]**  
> signal _host_ **[[group]]** _name_  
> signal _host_ **[[group]]** _name_ **=**  
> signal _host_ **[[group]]** _name_ **=** _host_  
> signal _host_ **[[group]]** _name_ **=** _host1 host2 host3 ..._  
> signal _host_ **[[group]]** _name_ **+=** _host_  
> signal _host_ **[[group]]** _name_ **+=** _host1 host2 host3 ..._  

Manage named host groups, such as "@all", "@lan" or "@webservers".

Names can be used instead of "host", in the form of _@group_, to signal service requests to a set of hosts. 

Resulting commands look like:

> signal _@group_ _service_ _args_

The thought of introducing an additional way to specify a group came up:

> signal _:group_ _service_ _args_

could change how _service_ is sent to group members:  
Iteratively, but stopping once a group member has accepted the request (instead of multicasting the request to all group members).  
One could use this when a service should be executed once only, while some hosts of that group may fail to do so.
