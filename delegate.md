> signal _host_ **[[delegate]]** _service_ _args_  

instead of asking _host_ to respond to _service_, as it would be the case with

> signal _host_ _service_ _args_  

ask host to forward the request to another host which is able to respond to _service_

There is no direct control over what host to forward the request to. After all, should you know which host you prefer, you wouldn't **[[delegate]]**, but ask _host_ directly.  
A service broker determines which host is suited. The decision process is currently not based on any metrics, like latency, load or reliability, but this may eventually be implemented into service broker.  
**[[delegate]]** is therefore meant for cases when you don't know, or don't care, which host you should send a request to, and instead want to leave it to serafena to figure that out.
