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
 * [[testament]] deposit, overview and show host disconnect actions 
* [[welcome]]   joining hosts receive a request to this service by a servicebroker
* [[group]]     manage @groups
* [[help]]      show usage summarisation of service

## user services
* [[status]]    some host or @group operational parameters (process count, load, installed packages count...) 
* [[x]]         pass command line to host or @group for execution
* [[backup]]   made backup a serafena service now, rather than launching from execute requestby "x" service.
* [[file]]     a set of mostly file system related commands, provided as facettes of file service  
* [[power]]    power broker (gembird/energenie programmable power strips management)
* [[socket]]   obsoleted, and completely replaced against ...  
* [[event]]    hosts may become members of the event group, to which event notifications are sent.

## recently added, not yet described
* [[query]]  information retrieval
* [[log]]
* [[pin]]  GPIO pins
* [[led]]  LED management through /sys/class/leds
* [[date]]

## experimental services
* [[periodic]]  manage execution schedules (current state is evaluation only)

## diagnostic services
* [[hostname]]  simple diagnostic service handler
* [[test]]      very volatile service handler, for writing ad-hoc tests

several more services have been added in the meantime, without being described here. Some of the described services may have received extensions also not described here. The [[help]] service is able to show the capabilities of current services.

## planned or thought of
* [[package]]  interface to the package manager, providing essential commands like list, install, remove, update ... . Meant to hide differences between different package manager and provide an access method common for all hosts.  What it needs is some service name wildcarding, to allow **[[pool]]** to choose the most appropriate flavour of service at install time.
