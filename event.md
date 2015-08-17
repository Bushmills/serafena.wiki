As generalisation of the former **[[socket]]** service, **event** replaces it.  

> signal @event **event** **socket** _mac_ _socket_ _name_ _state_  
> signal @event **event** **message** <text>  
> signal @event **event** **mail** from <sender> to <recipient>: <Subject>  

or, general form:

> signal host/group event <type> <args>

By responding to a request of the event service, hosts can be informed about events taking place.
Those are sent to members of group @event - a host which is not member of group @event will not receive event notifications.

Two event types are responded to right now, even though three are listed above: The mail type is just an alias of the message type, with args from <sender> to <recipient>: <Subject>  representing  the <text> argument of message type.

message type is currently used to plot text to the screen background, so it becomes a biff, a notification panel, and a text output console, looking like this:

![desktop screenshot](http://scarydevilmonastery.net/desktop.png)

[full size picture](http://scarydevilmonastery.net/desktop.png)

at the bottom right can the results of the other event type responded to be seen: socket update notifications result in changing the displayed icon, reflecting socket state. When a power broker receives a request to change state of a socket - no matter where that request came from - it informs members of the @event group. This update doesn't quite work yet on Android devices (though those are already responding to service requests at this point).
