
> @others  
> @pool  
> @servicebroker  
> @permanent   # not yet added  

**@others** contains @all minus myself.   
**@pool** generates the name(s) of host(s) acting as pool.  
**@servicebroker** figures out who the servicebroker(s) is (are).  
As this is a costly operation, relatively speaking, the last two groups also **cache** that information, by populating them with the found hostnames. This results in the groups losing their special "pretend" characteristic, and henceforth, they behaves like any other old group: reading from those groups results in returning the cached ("statically assigned") members.  

The groups will regain their "pretend" characteristic when all members are removed. This is done by:  

    signal host group servicebroker =
    signal host group pool =

on next reference, fresh results will be written to group again.  

**@permanent** group may contain hosts with a longer-than-average uptime  

[[pretend group]]s receive their special characteristic through a hidden file named ".pretend" in the [[group directory]].
An attempt to read from an empty group causes the group reading code to check for existence of that ".pretend" file. If existing, it is sourced. Its standard output will be taken as list of group members.  
The hidden .pretend file also prevents deletion of the group, causing it to show up even without members (real or generated)
