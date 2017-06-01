used for allowing one single munin node to acquire status data of many hosts, for inclusion into a single graph, or to satisfy general curiosity. example forms:

> signal _host_ **[[status]]**                    # compact status overview  
> signal _host_ **[[status]]** **processes**      # ps aux  
> signal _host_ **[[status]]** **packages**       # list of installed packages  
> signal _host_ **[[status]]** **volumes**        # show mount options of partitions with common filesystems  

I allow monitoring of several systems though this service, while only one - often the gateway - is queried by a remote munin server,  while not even running as full blown munin node itself. Instead, it provides services to the munin server through this script: https://github.com/Bushmills/-multi-host-munin-plugins
