show names of hosts with a testament deposited:  
> signal **@servicebroker** **[[testament]]**

____  
show the testament of the specified host:
> signal **@servicebroker** **[[testament]]** _host_

____  
deposit a testament, or extend an already deposited testament:  
> signal **@servicebroker** **[[testament]]** _host_ _commands ..._

____  
A **[[testament]]** lists the instructions the depositing hosts wishes to be executed when servicebroker is signalled a **[[disconnect]]** for host. The actions intend to undo host's introduction executed when it responded to a **[[welcome]]**. Depositing a testament can be repeated, commands will be appended to an already filed testament. Filing a testament with a servicebroker makes the associated commands available even if host parts by surprise.

An example of what commands a host may want to file is to remove the host from groups it added itself to.
