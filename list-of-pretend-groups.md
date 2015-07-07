
> @others  
> @pool  
> @servicebroker  
> @permanent   # not yet added  

**@others** contains @all minus myself.   
**@pool** generates the name(s) of host(s) acting as pool.  
**@servicebroker** figures out who the servicebroker(s) is (are).  
As this is a costly operation, relatively speaking, the last two groups also **cache** that information, by writing the found hostnames to the group. Next time one of these groups is referenced, the cached ("statically assigned") information is used instead.  

To force finding pool or servicebrokers again, remove the hosts from the group, by emptying the group, as in:

    signal host group pool =

on next reference, the results will be written to group again.  
**@permanent** group may contain hosts with a longer-than-average uptime  
