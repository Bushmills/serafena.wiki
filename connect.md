> signal **@servicebroker** **[[connect]]** _host_

servicebroker is informed that a new host may wish to participate, and undertakes actions to integrate it. The signal may come from a non-participant, for example, from an event hook of dhcp- or vpn servers.  

Those events from external sources don't need to know about "servicebrokers" to reach one. Knowing one arbitrary (participating) host is enough - that host can be asked to forward the event, as in:

    signal arbitraryhost signal @servicebroker connect newhost
  
