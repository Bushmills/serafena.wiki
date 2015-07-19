Generic invocation is:

> signal _host_ **[[power]]** _command_ _args_

_command_ are divided into two groups:
* talking to power strip
* administrative, such as name to device database related

____

first group commands are put into an orthogonal command/mode matrix:

> signal _host_ **[[power]]** _command_ _mode_ _args_

commands are:  on, off, toggle, status  
modes are: addr, name, socket

These commands affect power socket states, allowing them to be addressed by a method specified through _mode_:

* addr:  by power strip MAC and enumerated socket 1..4
* name:  by symbolic name, representing MAC, socket
* socket: by socket number alone, implying power strips locally connected to host. No provision exit yet to address more than one power strip - the thought is to enumerate sockets over all connected power strips on that host, sorted according MAC, thereby treating the power strips as one with higher socket count. Addressing by socket is done by service **[[power]]**, after determining the host to send a request to. Unless there is only one power strip connected altogether, it is not recommended to address a power strip by this method.

Examples:

    signal host power on addr 01:01:51:40:d0 2
    signal host power toggle addr 01:01:51:3a:64 4
    signal host power state name charger

command state returns 0 or 1, according to power state of the addressed socket.

____

The second command group doesn't address sockets or power strips. Instead, commands from this group are of informative nature, or administrate the name database.

____

create an alias _name_ for socket address _MAC_ _socket_:

> signal _host_ **[[power]]** **name** _MAC_ _socket_ _name_

Henceforth, _name_ can be used for addressing sockets

Leaving the name out returns the name assigned to the specified socket:

> signal _host_ **[[power]]** **name** _MAC_ _socket_

____

Resolve a name to MAC, socket (show what MAC, socket _name_ refers to)

> signal _host_ **[[power]]** **where** _name_

____

Return MAC(s) of power strips connected to _host_:  

> signal _host_ **[[power]]** **mac**

____

Show host name, followed by MAC  
Meant to be used like   
    signal @power power host

to aid rebuilding the database containing the MAC <-> host relationships:

> signal _host_ **[[power]]** **host**

____

Show MAC, socket of all names:

> signal _host_ **[[power]]** **where**

____

As the commands above are only processed by a host with the **[[power]]** service installed, you'd
generally not name a _host_ explicitely, but refer to a host of the **power** group. Those hosts are called "power brokers".

Hosts with Energenie Programmable Power Strips connected, controlled through the utility sispmctl, become power brokers. With the supplied version of the [serafena.welcome] (https://github.com/Bushmills/serafena/blob/master/signal.handler/serafena.welcome) configuration file, they assume this role automatically, and inform other hosts about their capability.  

Upon detection of an Energenie USB controlled power strip, those hosts install and enable the **[[power]]** service, make to other power brokers known what MAC the power strip connected to them has, and add themselves to the **power** group.

Therefore, the **[[power]]** service can be requested from a power broker like:

signal **:power** power _cmd_ _args_

The command to turn on the hot melt glue gun could then look like:  
    signal :power power on name gluegun

____

This **[[power]]** service replaces service **[[switch]]**, which delegated power strip specifics to an external "steckdose" script.  Service **[[power]]** integrates those specifics into the service, making an external script unnecessary.  
