    l@odroid:~$ s :power power on name skand

Any power broker will be able to identify the host which controls that socket. Therefore, the device asking for power switch doesn't need to know that host - it merely needs to send the request to any power broker. That's done by addressing one host from group "power", using :power as request receiver.

Alternative to specifying the socket by name ("name skand") is to address it by MAC ("addr MAC socket").
Names are soft, MACs and sockets aren't.
