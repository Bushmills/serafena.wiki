formatting used for describing services:  
> text in **bold** is a literal part of the command, "written as is"  
> so is bold linked text, as in **[[update]]**  
> variables and placeholders are _slanted_, to be replaced against meaningful values.  
> normal text is descriptive, not essential for the command, or not focused on here.

## system services
* [[pool]]      list or transfer services from pool to host or @group
* [[update]]    asks host or @group to update installed service handlers from pool
* [[service]]   manipulate service handler on host or @group
* [[signal]]    signal a service request to a specific host or @group
* [[variable]]  interface to data storage
* [[inventory]] maintain service -> host mapping.
It also provides, as [[facette]]s, these services:
 * [[provider]]  obtain information who provides a specified service
 * [[delegate]]  forward service request to a provider
 * [[connect]]
 * [[disconnect]]
 * [[lost]]   -  or maybe  [[parted]]  or a short word, meaning "With this service I pass instructions on to you, meant to be executed in the situation that I'm not available any longer". I may call it **[[testament]]**, as the synonym **will** is too ambiguous here.  
* [[welcome]]   joining hosts receive a request to this service by a servicebroker
* [[group]]     manage @groups
* [[x]]         pass command line to host or @group for execution
* [[help]]      show usage summarisation of service

## user services
* [[status]]    some host or @group operational parameters (process count, load, installed packages count...) 
* [[switch]]    power broker (gembird/energenie programmable power strips management)
* [[switched]]  receiver of power socket change events

## experimental services
* [[periodic]]  manage execution schedules (current state is evaluation only)

## diagnostic services
* [[hostname]]  simple diagnostic service handler
* [[test]]      very volatile service handler, for writing ad-hoc tests
