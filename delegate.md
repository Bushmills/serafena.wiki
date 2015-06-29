ask _host_ to forward a request to another host which is able to respond to _service_:

> signal _host_ **[[delegate]]** _service_ _args_

The more general form of requesting a service, as in:

> signal _host_ _service_ _args_  

will ask _host_ to execute _service_ instead, requiring _host_ to be able to respond to _service_.

**[[delegate]]** is therefore meant for cases when you don't know, or don't care, which host you should send a request to, and instead want to leave it to serafena to figure that out.
A service broker determines which host is suited. The decision process is currently not based on any metrics, like latency, load or reliability, but this may eventually be implemented into service broker.  
There is no direct control over what host to forward the request to. After all, should you know which host you prefer, you wouldn't **[[delegate]]**, but ask _host_ directly.  
