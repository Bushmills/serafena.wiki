> signal _host_ **[[group]]**  
> signal _host_ **[[group]]** _name_  
> signal _host_ **[[group]]** _name_ **=**  
> signal _host_ **[[group]]** _name_ **=** _host_  
> signal _host_ **[[group]]** _name_ **=** _host1 host2 host3 ..._  
> signal _host_ **[[group]]** _name_ **+** _host_  
> signal _host_ **[[group]]** _name_ **+** _host1 host2 host3 ..._  
> signal _host_ **[[group]]** _name_ **-** _host_  
> signal _host_ **[[group]]** _name_ **-** _host1 host2 host3 ..._  
> signal _host_ **[[group]]** _name_ **member** _host_  
> signal _host_ **[[group]]** _name_ **dead**  

Manage named host groups, such as "all", "lan" or "webservers".

Names can be used instead of "host", in the form of _@group_, to signal service requests to a set of hosts. 

Resulting commands look like:

> signal _@group_ _service_ _args_

**member** tests whether _host_ is member of _group_, and returns the result by printing 0 (no) or 1 (yes).  
Multiple hosts to test against will eventually be allowed.  
Resulting output is expected to look like:  

    0 host1 group
    1 host2 group
    1 host3 group

**dead** uses fping on all members of the specified group, and reports those who don't respond.  
Using 

> **signal @all [[group]] all dead**  

will therefore ask every host localhost has in its group all to ping every host they have in their local group "all" - quite a lot of pinging breaking loose. Ideally, output should be empty - any host listed is worth to investigate.

>  **signal @all [[group]] - $(signal localhost [[group]] all dead)**  

removes all hosts which can't be reached by localhost from group all on all hosts.  
In practice, two steps would be taken, to avoid (trying to) signal removal to the non-responding hosts:  

>  **signal localhost [[group]] all - $(signal localhost [[group]] all dead)**  
>  **signal @all [[group]] all = $(signal localhost [[group]] all)**  

or, using the sl and sa shortcuts:

>  **sl [[group]] all - $(sl [[group]] all dead)**  
>  **sa [[group]] all = $(sl [[group]] all)**  

First command updated local group all, by removing non-responding hosts.  
2nd command asks the remaining hosts - those in the updated group all - to accept a duplicate of local group all.


----
**pretend groups** have been added.  
Members of pretend groups are determined algorithmically.  
Still, hosts may be statically assigned to pretend groups - in which case, the automatic features are disabled, and they behave like any other group.  
Removing all hosts from such a group will turn algorithmic host list generation on again.  

Examples for pretend groups are:  
> @others
> @pool
> @servicebroker
> @permanent

**@others** contains @all minus myself. **@pool** generates the name(s) of host(s) acting as pool. **@servicebroker** figures out who the servicebroker(s) is (are).  
As this is a costly operation, relatively speaking, the last two also **cache** that information, by
writing the found hostnames to the group. Next time one of these groups is referenced, the cached ("statically assigned") information is used instead.  
To force finding pool or servicebrokers again, remove the hosts from the group, by emptying the group, as in:

    signal host group pool =

on next reference, the results will be written to group again.  
**@permanent** group may contain hosts with a longer-than-average uptime  

----

The thought of introducing an additional way to specify a group came up:

> signal _:group_ _service_ _args_

could change how a request is sent to group members:  
Iteratively, but stopping once a group member has accepted the request (instead of multicasting the request to all group members).  
One could use this when a service should be executed once only, while some hosts of that group may fail to do so.
