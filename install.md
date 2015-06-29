Copy a service handler from pool to host:

> signal _host_ **[[install]]** _service_

planned, but not implemented yet, is the form:

> signal _host_ **[[install]]** _service1 service2 service3 ..._

A newly installed [[service]] is still inactive ([[state]] is off), and needs to be enabled before it responds:

> signal _host_ **[[service]]** _service 1_

To disable a service, use

> signal _host_ **[[service]]** _service 0_

The execute permission of the file is used to determine state.

It is thought of mirroring the execute permission from [[pool]] to local copy, thereby providing a mechanism to set defaults - new services can start enabled or disabled, depending on their setting in [[pool]].

Removal of an installed service handler is done with [[uninstall]].
