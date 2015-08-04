Or rather, Applications and History

Now what's this good for? What can you do with it?  
I honestly have no idea what *you* can use this for. Maybe it helps to tell what I'm using it for:   
   There were initially 2 things I needed a solution for: my programmable power strips, 
and my NAS (not) triggering backups on the computers connected to the LAN.  

____
programmable power strips
____
The power strips problem to solve was this: Using the [GemBird/EnerGenie USB power strips](http://www.energenie.com/item.aspx?id=7556), with single board computers (SBCs) which tend to have 2 or 3 USB ports each - and a load of mass storage devices, I/O devices like mice, keyboards, numeric keypads, card readers, WiFI and bluetooth adapters etc - there was no convenient way to connect two or more power strips to one computer, other than through a USB hub, which I wanted to avoid: After all, there are plenty of USB sockets, just not many on one single computer. I ended up with one connected to [my WiFi router](http://www.tp-link.com/en/products/details/cat-9_TL-WDR3600.html) (which has two USB ports) , another one to a [Cubieboard 1](http://docs.cubieboard.org/products/start#cubieboard1) (two USB ports too, but because of a SATA storage device connected this machine was less prone to need one USB port for mass storage. Furthermore, that device has on-board flash in addition to its SD card slot. To the other USB port, a numeric keypad is connected), and a third power strip to a [Banana Pi](http://www.bananapi.org/p/product.html) (two USB ports, an USB extension cable on the other port, for more conveniently connecting removable storage temporarily to the device) 
The power sockets are controlled by two 
[ numeric USB keypads](http://www.trust.com/en/all-products/14522-numeric-keypad--usb-hub),
again connected to different devices, by desktop icons, and by Android mobile devices. The desktop icons should reflect socket state, no matter where a switch event originated from.  
Obviously the involved devices needed to do some talking to each other. It was obvious too that several devices would be involved in a single power controlling event.  
Hardcoding the knowledge what devices to talk to felt wrong, especially as the environment could be called "volatile" - I wanted to be able to pull things apart, reassemble them in a different way, and be able to return to working order without redesigning the setup, or edit a zillion of config files on different computers.  
That was when it became clear that I wanted to limit the amount of knowledge each individual device had about the setup, and put that knowledge into "the net".  
I'm now able to simply plug any power strip into any available USB port, and refer to the power sockets by symbolic name, which I can use to send power events to, or read from. Configuration effort when replugging is now zero, serafena will know how and where to find the strips.
____
backup
____
At the same time, another problem needed a better solution: Backups to NAS. Through the years, my backup script had evolved into a pretty workable shape. Singular because it is the same script, used on many different devices. Generalities put into script, small amounts of optional device specifics into a sourced config file on the device. This was a proven system which I didn't want to abandon. Script would be executed on each device, which would proceed with an "active" backup to a "passive" storage device in the net - my NAS.  
Should NAS trigger backups on device, the solution would be straightforward - simply ssh to each device, and launch the backup - so it seemed. It turned out that this NAS (a Zyxel NSA320 with [FFP](http://zyxel.nas-central.org/wiki/FFP-stick) extension) needed some more work for unattended remote logins, as it came up with some library version conflict when trying to run ssh from a cronjob, while interactively, from console, everything was fine.  
Rather than focusing on solving this problem, I noticed that both the power strip requirements, and the backup trigger from NAS to online devices, belonged to the same problem domain: messaging requests or intentions to various targets.
That's when I started putting a simple command dispatcher together, called from xinetd. netcat was used to send the triggers.  
This worked just fine - no surprise, complexity was low too.  I started to think "What else could I use this for" - specifically for and with problems involving a few machines. I remembered a task which I had put aside some time ago, because I had no satisfactory solution at that time:

____
 Multi-host [munin](http://munin-monitoring.org/) graphs.
____
Munin, actually [hosted on github](https://github.com/munin-monitoring/munin) too, could be seen as a Network Monitoring System, only that it can monitor and graph a lot of other things than networks. Commonly, a munin server acquires data from munin nodes - those run a thin software layer, interfacing periodical server polls to calls of plugins on the node. Those produce the data, which is returned to the server, and voila, [pretty pictures](http://demo.munin-monitoring.org/).  
Easy too. Unless somebody wants a graph, displaying data collected from many machines which are not munin nodes. One could put the knowledge how to contact and acquire data from other machines into a plugin on one machine, which is polled by server. But as one wants to keep the plugins simple, this is not really the place to code networked data exchange basics into.  But here I had now the right framework, able to do just that. Therefore, multi-host munin plugins was the next application - given that the whole LAN-wide data acquisition was now just a single line consisting of a simple command, the resulting plugins became rather simple too. They currently show:
* [graph](http://demo.munin-monitoring.org/vpn/odroid.vpn/processes_lanwide.html) / [source](https://github.com/Bushmills/-multi-host-munin-plugins/blob/master/processes-lanwide) : count of processes
* [graph](http://demo.munin-monitoring.org/vpn/odroid.vpn/packages_lanwide.html) / [source](https://github.com/Bushmills/-multi-host-munin-plugins/blob/master/packages-lanwide) : count of installed packages
* [graph](http://demo.munin-monitoring.org/vpn/odroid.vpn/uptime_lanwide.html) / [source](https://github.com/Bushmills/-multi-host-munin-plugins/blob/master/uptime-lanwide) : uptimes
* [graph](http://demo.munin-monitoring.org/vpn/odroid.vpn/entropy_lanwide.html) / [source](https://github.com/Bushmills/-multi-host-munin-plugins/blob/master/entropy-lanwide) : entropy
* [graph](http://demo.munin-monitoring.org/vpn/odroid.vpn/forks_lanwide.html) / [source](https://github.com/Bushmills/-multi-host-munin-plugins/blob/master/forks-lanwide) : forks per second
* [graph](http://demo.munin-monitoring.org/vpn/odroid.vpn/load_lanwide.html) / [source](https://github.com/Bushmills/-multi-host-munin-plugins/blob/master/load-lanwide) : 15 minute load averages
* [graph](http://demo.munin-monitoring.org/vpn/odroid.vpn/memused_lanwide.html) / [source](https://github.com/Bushmills/-multi-host-munin-plugins/blob/master/memused-lanwide) : RAM use

Still a lot of duplicated code - the plugins differ from each other by minute aspects only: Seen one, seen all. Those may be good candidates for what munin calls multigraph plugins, but that's a different construction site.

Please ignore the way numbers and text are formatting in the legend and table of values in the graphs. Those aren't quite right - this munin version is from trunk, and actively being worked on.  

Next step was thinking of replacing a parallel remote command execution facility, named ansible, which I was evaluating, as a precursor of getting into puppet management of network server configuration. Some aspects of ansible didn't please me, especially the cumbersomeness, or even impossibility, to get command line variable expansion right. From "thinking" to "adding a remote execution service" it was only a small step, and it got expansion right this time! The result I found much more useful than the package I had installed for the same purpose before.  
This was when the service management layer, already present in a rudimentary form then, was also refined,and is pretty much the state of this whole concoction at time of writing on 2015Jun28. Partly implemented, just enough to toy with for evaluation purpose, are management for viewing/adding/removing periodic service requests - timed triggers.  
Now serafena has become the first tool I turn to when I need something to be done which involves other hosts. Many small things which I postponed are now handled nicely. For example, the versions of openvpn for ARM tend to stop talking through the tunnel once every so often. Reloading openvpn is the workaround. Detection of malfunction is done through keep-alive ping - but what, if the cause of failing communication is a different one? A voting system, querying other hosts, gives a pretty reliable answer. The action to take is based on that answer now.  