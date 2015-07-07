> signal _host_ **[[signal]]** _host_ _args_

mostly meant to provide an interface for a local "signal" script, which wants to take advantage of @group addressing or to be ignorant of serafena installation specifics, like port.
The local script can then signal to localhost (no network needed) to signal to remote host (local script may not know/want to know how, but serafena knows)  
services don't need this - they can signal; they don't need to signal their intention to signal.

Another purpose is hiding roles of hosts towards external (non-participating) hosts, which are still entitled to send message requests. Example:  
A VPN server, which is not a serafena host, may signal when a serafena host connects to or disconnects from the VPN.  
The serafena host to deal with these events is the servicebroker. It wants to know, because it is supposed to update the inventory when a host joins, or drops out.  
But the VPN server doesn't (want/need to) know about servicebrokers. It merely wants to get the information about a connecting or disconnecting host posted.  
It *does* know about a serafena host, but not about it's role: The LAN gateway.  
What VPN server can do now is to signal to LAN gateway the request to signal to a servicebroker that a particular host has connected or disconnected. These requests looks like:  

> signal _host_ **[[signal]]** **@servicebroker** **connect** _host_  
> signal _host_ **[[signal]]** **@servicebroker** **disconnect** _host_  

and literally:

    signal buffalo signal @servicebroker $1 $host

(host is passed in variable, and event type - connect or disconnect - passed as argument)  
The command version of **signal** is a very simple shell function, only able to signal to a single host, no @groups supported. Those are not needed, because expanding of group @servicebroker is delegated with the request to buffalo.

