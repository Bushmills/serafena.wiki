An **event** is in some respects the opposite of a request. Still, requests are used to deal with **[[events]]**.  

Hosts which are interested in being informed about **[[events]]** add themselves to the **[[group]]** "event". They must also provide services to respond to specific events.

Hosts which become aware of an event taking place, signal to member of event group, by requesting to respond to event with a service they deem appropriate.

The only events signalled and responded to at this time (2015Jul18) are power strip commands. When such a command has been executed, the executing host, through its service **[[power]]**, informs event group members by requesting service **[[socket]]**, passing affected socket and its new state along to them, as arguments sent along with with the request.
