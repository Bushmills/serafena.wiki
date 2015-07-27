Introducing multi-facetted services, starting with service **[[inventory]]**:

Frequently, a group of services are associated with a host role.  
Prior to [[facette]]s those services could be managed as discrete service handler files, or in one service handler, provided as subcommands.  

There different approaches looked like either:  

    signal host service subcommand1
    signal host service subcommand2

installing one single service handler provided all subcommands.

or like - if subcommand were implemented as discrete services - :

    signal host service1  
    signal host service2

each service required its own service handler.

Clearly, the second approch is cumbersome, if the goal is to provide several services which are functional related, or dependent on each other. But the first approach introduced the need of greater verbosity for formulating a request.

To combine the best of both approaches, [[facette]]s were introduced:

A single service handler contains the code for all related services.  
An extra line is added for each facette, giving the facette name (using a specific syntactic rule).  
During installation of that service handler to a host, those lines are extracted.  
Actual representation of facettes in the service handler directory is as symbolic links from facettes to the actual service handler. These symlinks are created during installation, and removed when service gets uninstalled.

That mentioned "specific syntactic rule" is now a @FACETTE **[tag](tags)**:

    # @FACETTE name1 name2 name3

multiple @FACETTE lines may exist, in which case they are all considered. Therefore, the above example can also be written as:

    ... (some text)
    # @FACETTE name1
    ... (some code)
    # @FACETTE name2
    ... (some more code)
    # @FACETTE name2

A good convention could be to use a @FACETTE **[tag](tags)** right above the function which implements the code for that particular **[[facette]]**.

Dispatching to code within a service handler which deals with a request to a **[[facette]]** of a service is easy:  
The service handler receives the name of the desired facette as the value assigned to variable $service.  
Rather than bulding a case statement, or the equivalent using if/elif flow control, I like to dispatch by function name, as in:


    facette_foo()  { echo "code for facette foo"; }
    facette_bar()  { echo "code for facette bar"; }
    # in $service is the requested facette passed:
    type -t facette_$service > /dev/null &&
    facette_$service $@

This construct modularises code for **[facette](facette)** better than - possibly nested - conditionals do. I find it easier to maintain, specifically, to extend.

It is thought of combining all "system" services into one single service handler, every system service a facette of that server handler. Those services may also be integrated with "the actual server", which is the script, invoked by xinetd. It is currently named "dispatch" but could get renamed to "serafena" any time. Letting that file deal with incoming requests and reply to them at the same time should, in addition to simplifying bootstrapping serafena on new hosts, also speed up execution a bit.

