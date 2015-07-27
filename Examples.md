Show a list of service, install locally (sl = "signal localhost")  
> [[sl service list]]
----





ask all participating hosts to update their services from [[pool]] to the current/most recent version:

    signal @all update

I have aliased "signal @all" to "sa", therefore this could have been written as:

    sa update

ask for a list of [[services]] host is able to respond to:

    signal host services

which may show output like:

    an  1435158690 service        odroid     disable or enable service
    an  1435184204 status         odroid     collect and print machine statistics
    an  1435196008 switched       odroid     power strip socket state has changed.
    an  1435259875 uninstall      odroid     remove installed service
    an  1435305025 update         odroid     update local service handlers from pool.
    an  1435309153 x              odroid     execution service
    an  1435414399 services       odroid     list services handled by signal handler
    an  1435416621 install        odroid     install new service from pool
    an  1435416914 servicebroker  odroid     know which host offers which service.
    aus 1435309068 periodic       odroid     maintain list of periodic service requests

second row shows time stamp of service handler, used for determining whether [[update]]s are available.


query whether host is able to respond to service backup:

    signal host services backup

broadcast query to all hosts who can respond to service backup

    signal @all services backup

query service broker for a list of hosts able to respond to service backup:

    signal localhost provider backup

figure out which hosts are service brokers (services [[provider]] and [[delegate]] help hiding the need to know):

    signal @all services servicebroker

ask service broker on host to completely reinitialise the inventory of hosts and services:

    signal host servicebroker inventory

transparently query a service broker:

    signal localhost provider switched switch pool

(this asks an available service broker - through the local "provider" service request - to return lists of hosts answering to service requests  switched, switch, pool. The resulting output look like this:

    odroid
    buffalo cubie
    buffalo

serafena will figure out by itself which hosts act as service brokers.

check (visually) whether clocks on participating hosts are in synchronisation:

    signal @all x date

output produced by the above command:

    banana: Sa 27. Jun 18:25:44 CEST 2015
    odroid: Sa 27. Jun 18:25:44 CEST 2015
    buffalo: Sat Jun 27 18:25:44 CEST 2015
    cubie: Sa 27. Jun 18:25:44 CEST 2015
    radxa: Sa 27. Jun 18:25:44 CEST 2015
    raspberry: Sa 27. Jun 18:25:44 CEST 2015

as I have aliased the command "signal @all x" to "sax", the above command can also be written as

    sax date

expansion and substitution:

    signal @all x 'for i in {0..2}; do printf " <%s %d>" "$HOSTNAME" "$i"; done; printf "\n"'

    odroid:  <odroid 0> <odroid 1> <odroid 2>
    buffalo:  <buffalo 0> <buffalo 1> <buffalo 2>
    banana:  <banana 0> <banana 1> <banana 2>
    radxa:  <radxa 0> <radxa 1> <radxa 2>
    cubie:  <cubie 0> <cubie 1> <cubie 2>
    raspberry:  <raspberry 0> <raspberry 1> <raspberry 2>

same as multi lined output:

    signal @all x 'for i in {0..2}; do printf " <%s %d>\n" "$HOSTNAME" "$i"; done'

    odroid:  <odroid 0>
    odroid:  <odroid 1>
    odroid:  <odroid 2>
    buffalo:  <buffalo 0>
    buffalo:  <buffalo 1>
    buffalo:  <buffalo 2>
    banana:  <banana 0>
    banana:  <banana 1>
    banana:  <banana 2>
    cubie:  <cubie 0>
    cubie:  <cubie 1>
    cubie:  <cubie 2>
    radxa:  <radxa 0>
    radxa:  <radxa 1>
    radxa:  <radxa 2>
    raspberry:  <raspberry 0>
    raspberry:  <raspberry 1>
    raspberry:  <raspberry 2>

data storage: list all [[variable]]s on host:

    signal host variable

data storage: query [[variable]] foo, returning contents

    signal host variable foo

data storage: assign value to [[variable]]:

    signal host variable foo = value

data storage: unset/erase [[variable]] foo:

    signal host variable foo =


[[install]] and enable new [[service]] foo from [[pool]] on all hosts:

    signal @all install foo        # install service
    signal @all service foo 1      # enable service

The last command may eventually have to be:

    signal @all service enable foo

This to allow less ambiguous interpretation of additional forms, as well as easier adding new subcommands:

> signal _host_ **[[service]]** **cat** _service_             # replacement for:  signal _host_ **[[cat]]** _service_  
> signal _host_ **[[service]]** **disable** _service_         # replacement for:  signal _host_ **[[service]]** _service_ **0**  
> signal _host_ **[[service]]** **install** _service_         # replacement for:  signal _host_ **[[uninstall]]** _service_  
> signal _host_ **[[service]]** **uninstall** _service_       # replacement for:  signal _host_ **[[install]]** _service_  



Request avalanching:  

    signal @all signal @all signal @all hostname | nl

correctly outputs n³ lines where n is the number of participating hosts.  
The small step towards a selfsustaining amplification attack is left as exercise to the reader.
 
