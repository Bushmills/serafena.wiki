    signal host x commandline
    signal host x 'commandline'


"x" is shorthand for "execute". Through this service request is a command sent to other hosts, and executed there. Output is being returned, prefixed with the respective host name.

Enclosing the command line with single quotes inhibits variable expansion on the host where the command is issued. Instead, expansion takes place on the host where command is executed.

