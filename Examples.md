ask all participating hosts to update their services from pool to the current/most recent version:

    signal all update

ask for a list of services <host> is able to respond to:

    signal <host> services

query whether <host> is able to respond to <service>:

    signal <host> services <service>

broadcast query to all hosts who can respond to <service>

    signal all services <service>

query service broker for a list of hosts able to respond to a service:

    signal localhost provider <service>

ask service broker to completely reinitialise the inventory of hosts and services:

    signal <host> servicebroker inventory

check (visually) whether clocks on participating clock are in synchronization:

    signal all x date
output produced by the above command:

    banana: Sa 27. Jun 18:25:44 CEST 2015
    odroid: Sa 27. Jun 18:25:44 CEST 2015
    buffalo: Sat Jun 27 18:25:44 CEST 2015
    cubie: Sa 27. Jun 18:25:44 CEST 2015
    radxa: Sa 27. Jun 18:25:44 CEST 2015
    raspberry: Sa 27. Jun 18:25:44 CEST 2015



