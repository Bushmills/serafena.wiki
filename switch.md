> signal _host_ **switch** _socket_  
> signal _host_ **switch** _socket_ _state_

service **[[switch]]** will be replaced against service **[[power]]** anytime soon.  
service **[[switch]]** is hereby declared obsolescent.

power brokers delegate requests related to programmable power strips to owners - to those machines are the power strips actually connected, or those owner know how to address specific power strips (in case of power strips connected to WLAN or Ethernet, rather than USB or IR controlled devices).  
_socket_ can be numbered or named.  
For numbered sockets, all available power strips are represented as one large power strip, housing all sockets, consecutively enumerated, ordered by MAC or serial number. Removing one power strip may mess up addressing.  
Names map sockets to labels, identifying power strips by MAC or serial number.

Power brokers may be, but don't have to be identical to power strip owners. To any power broker, requests related to any power strip, can be sent to.
