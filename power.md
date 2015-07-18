Generic invocation is:

> signal _host_ **[[power]]** _command_ _args_

_command_ are divided into two groups:
* talking to power strip
* administrative, such as name to device database related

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

command state returns 0 or 1, according power state of the addressed socket.


The second command group doesn't address sockets or power strips.  
creates an alias _name_ for socket address _MAC_ _socket_:

> signal _host_ **[[power]]** **name** _MAC_ _socket_ _name_

Henceforth, _name_ can be used with socket addressing comments

Leaving the name out returns the given name for the specified socket:

> signal _host_ **[[power]]** **name** _MAC_ _socket_

Resolve a name to MAC, socket (show what MAC, socket _name_ refers to)

> signal _host_ **[[power]]** **where** _name_

Show MAC, socket of all names:

> signal _host_ **[[power]]** **where**

As the commands above are only processed by a host with the **[[power**]] service installed, you'd
generally not name a _host_ explicitely, but refer to a host of the **power** group. Those hosts are called "power brokers".
 
Hosts with Energenie Programmable Power Strips connected, controlled through the utility sispmctl, become power brokers. With the supplied version of the [serafena.welcome] (https://github.com/Bushmills/serafena/blob/master/signal.handler/serafena.welcome) configuration file, they assume this role automatically, and inform other hosts about their capability.  

Upon detection of an Energenie USB controlled power strip, those hosts install and enable the **[[power]]** service, make to other power brokers known what MAC the power strip connected to them has, and add themselves to the **power** group.

Therefore, the **[[power]]** service can be requested from a power broker like:

signal **:power** power _cmd_ _args_

The command to turn on the hot melt glue gun could then look like:  
    signal :power power on name gluegun

WIP
____


replacement for service **[[switch]]**, which delegated specifics to external "steckdose" script.  
service **[[power]]** integrates those specifics into the service, making an external script unnecessary.  

Any host may now ask any member of group power to access their connected devices, using one of three provided addressing modes:
 
* by MAC, socket
* by assigned device name
* by socket

Most flexible method is by assigned device name. By MAC, socket is the least ambiguous method, but requires a higher level of detail knowledge about the addressed device (the power strip MAC, and the socket number a device has been connected to). By socket alone is a way if the host <-> power strip MAC relation has already been determined - this method is used when **[[power]]** service delegates a switch event to the host with physical access to the addressed power rail.  
I recommend using name addressing for general use. Referring to a device by name results in service **[[power]]** to first translate name to MAC+socket, then sends the event to host with MAC connected, specifying slot on that device.  
service **[[power]]** also provides facilities to assign MAC+slot pairs to names and query them.

... WIP ...

    power on/off/toggle/state  addr MAC socket    # device on socket at addr MAC on/off/toggle/state
    power on/off/toggle/state  name devicename    # device with name on/off/toggle/state
    power on/off/toggle/state  socket n           # device on socket on power strip connected to localhost on/off/toggle/state

    power translate addr MAC socket       convert MAC socket to device label
    power translate name name             convert device label to MAC socket
    power give name MAC socket name       give a name to device plugged into MAC socket
