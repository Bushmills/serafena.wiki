formatting used for describing services:  
> text in **bold** is a literal part of the command, "written as is"  
> so is bold linked text, as in **[[update]]**  
> variables and placeholders are _slanted_, to be replaced against meaningful values.  
> normal text is descriptive, not essential for the command, or not focused on here.

* [[install]]   add a new service handler from pool to host or @group
* [[uninstall]] remove a service handler from host or @group
* [[pool]]      list services, available for installation from pool, or deliver service handler to host or @group
* [[update]]    asks host or @group to update installed service handlers from pool
* [[services]]  show list of service handlers on host or @group
* [[service]]   manipulate service handler on host or @group
* [[signal]]    signal a service request to a specific host or @group
* [[variable]]  interface to data storage
* [[provider]]  obtain information who provides a specified service
* [[delegate]]  forward service request to a provider
* [[servicebroker]]  inventory of services on hosts, is queried by "provider" service 
* [[group]]     manage @groups
* [[x]]         pass command line to host or @group for execution

* [[periodic]]  manage execution schedules (current state is evaluation only)
* [[status]]    some host or @group operational parameters (process count, load, installed packages count...) 
* [[switch]]    power broker (gembird/energenie programmable power strips management)
* [[switched]]  receiver of power socket change events
