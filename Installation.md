Closest thing to an installation procedure at this time is the "deploy" function in the serafena support script. It is intended to add an "install" bootstrap facette to the **[[pool]]** service, but currently that exists only in a rudimentary form.

files layout as used by myself now:

    directory                                  files
    ---------------------------------------------------------------------------------------------
    /etc
    /etc/xinetd.d                              signal
    /etc/xinetd.d/signal.handler               dispatch service_*
    /etc/xinetd.d/signal.handler/fragments     error fatal warning notice members
    /usr/local/bin                             serafena
    /misc/bin                                  signal sl s sa sax x

It is recommended to install services **[[pool]]** and **[[inventory]]** on the first host: having both [[role]]s of pool and service broker available makes bootstrapping the next nodes easier. Roles can still be moved to the more definitive hosts later.

/misc/bin is an automounted common directory, available on all serafena nodes. My WLAN router provides that directory, because this box has the highest likeliness of being up and running all the time. That box down also means "no internet", and efforts towards bringing that box up again will be immediate and intense. In addition, that box has been running stable and reliably in the past, not being a candidate for frequent changes of setup.

    signal :pool installer

is a good start now for bootstrapping new hosts. Execute this from any serafena host, it will generate and print a command which can be pasted or typed on the command line of the new host. It needs xinetd, netcat and bash, and has only been tested on Debian and derivatives. The configuration of code providing pool is closely matched (naturally, as it is self-reflectively provided by pool).
 
