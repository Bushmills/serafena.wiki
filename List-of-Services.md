examples of service requests use this formatting:  
> text in **bold** is a literal part of the command, "written as is"  
> so is bold linked text, as in **[[update]]**  
> _italisized_ words are variables, placeholders. replaced against meaningful values.  
> normal text is descriptive, not essential for the command, or not focused on here.

* [[install]]   add a new service handler from pool to host
* [[uninstall]] remove a service handler from host
* [[pool]]      list services, available for installation from pool, or deliver service handler to host
* [[update]]    asks host(s) to update installed service handlers from pool
* [[services]]  show list of service handlers on host
* [[service]]   manipulate service handler on host
* [[variable]]  interface to data storage
* [[provider]]  obtain information who provides a specified service
* [[delegate]]  forward service request to a provider
* [[servicebroker]]  inventory of services on hosts, is queried by "provider" service 
* [[group]]     manage named host groups
* [[x]]         pass command line to host for execution

* [[periodic]]  manage execution schedules
* [[status]]    some host operational parameters (process count, load, installed packages count...) 
* [[switch]]    power broker (gembird/energenie programmable power strips management)
* [[switched]]  receiver of power socket change events
