obsoleted by **[[event]]** service.

requested by a **[[power]]** brokers, when a **[[power]]** sockets changing command was executed. The request is sent to members of **[[group]]** "event". By providing the service **[[socket]]**, they will be able to obtain information about socket state changes, and respond to them.

Arguments passed are, in this order:
* MAC of affected power strip.
* socket number on affected power strip.
* symbolic name of device plugged into socket, or MAC.socket of none assigned.
* 0 or 1, reflecting new sockets state.
