used for allowing one single munin node to acquire status data of many hosts, for inclusion into a single graph, or to satisfy general curiosity. example forms:

> signal _host_ **[[status]]**                    # compact status overview  
> signal _host_ **[[status]]** **processes**      # ps aux  
> signal _host_ **[[status]]** **packages**       # list of installed packages  
> signal _host_ **[[status]]** **volumes**        # show mount options of partitions with common filesystems  
