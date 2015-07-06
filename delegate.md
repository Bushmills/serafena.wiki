ask _host_ to forward a request to another host which is able to respond to _service_:

> signal _host_ **[[delegate]]** _service_ _args_

Removal candidate - see **[[provider]]** for the reason, and the alternative.  

The more common form of requesting a service, as in:

> signal _host_ _service_ _args_  

will ask _host_ to execute _service_ instead, requiring _host_ to be able to respond to _service_.

**[[delegate]]** is therefore meant for cases when you don't know, or don't care, which host you should send a request to, and instead want to leave it to serafena to figure that out.
A service broker determines which host is suited. The decision process is currently not based on any metrics, like latency, load or reliability. Instead, a random host is picked.  
This may eventually be changed.  
There is no direct control over what host to forward the request to. After all, should you know which host you prefer, you wouldn't **[[delegate]]**, but ask _host_ directly.  

For service requests, intended to try a list of hosts until successful, the **[[group]]** syntax

    :group 

is considered for specifying a group, instead of

    @group  


Example:  

> for i in {0..9}; do signal localhost delegate hostname; done  

will execute service "hostname" on a random host providing that service.



