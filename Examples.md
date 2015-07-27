[[sl service list]]       # show a list of services, installed locally (sl = "signal localhost")  
[[sl help service]]       # ask localhost for short help on service service  
[[s radxa group]]         # show all groups on host radxa  
[[s banana group]]        # show all groups on host banana  
[[s :others hostname]]    # ask exactly one host from group "others" for its hostname  
[[s @others hostname]]    # ask all hosts from group "others" for their hostnames  
[[s @all x date]]         # ask all hosts from group "all" to execute the "date" program  
[[sax date]]              # same, using shortcut "sax" for "signal @all x"  
[[s :sb provider power]]  # ask one service broker for hosts providing power services  
[[s :power power where]]  # ask one power broker for a list of assigned sockets  
[[s :power power on name skand]]  # ask a power broker to power the socket named "skand"  
[[s radxa group lan to cubie]] # ask radxa to copy its lan group to cubie  
[[sa group others dead]]  # ask every host (sa = signal all) to ping every other host  
[[sa update]]             # ask every host to update its installed services from pool  
[[s radxa service install test]]  # ask host radxa to fetch and install service test from a pool  
