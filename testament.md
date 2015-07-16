> signal **@servicebroker** **[[testament]]**  
> signal **@servicebroker** **[[testament]]** _host_  
> signal **@servicebroker** **[[testament]]** _host_ _commands ..._  

shows all hosts with a testament deposited, the testament of the specified host, or deposits a testament.  
Depositing a testament can be repeated, commands will be appended to an already filed testament.

A **[[testament]]** lists the instructions the depositing hosts wishes to be executed when servicebroker is signalled a **[[disconnect]]** for host. The actions intend to undo host's introduction executed when it responded to a **[[welcome]]**. Filing them with a servicebroker makes them available even if host parts by surprise. Removing the host from groups it added itself to is an example of actions to put into a testament.
