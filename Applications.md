Or rather, Applications and History

Now what's this good for? What can you do with it?  
I honestly have no idea what *you* can use this for. Maybe it helps to tell what I'm using it for:   
   There were initially two things I needed a solution for: my programmable power strips, 
and my NAS (not) triggering backups on the computers connected to the LAN.


[[Programmable power strips]]  
[[Backup]]  
[[Multi-host munin graphs]]  
[[remote execution and parallel administration]]  

Next step was thinking of replacing a parallel remote command execution facility, named ansible, which I was evaluating, as a precursor of getting into puppet management of network server configuration. Some aspects of ansible didn't please me, especially the cumbersomeness, or even impossibility, to get command line variable expansion right. From "thinking" to "adding a remote execution service" it was only a small step, and it got expansion right this time! The result I found much more useful than the package I had installed for the same purpose before.  
This was when the service management layer, already present in a rudimentary form then, was also refined,and is pretty much the state of this whole concoction at time of writing on 2015Jun28. Partly implemented, just enough to toy with for evaluation purpose, are management for viewing/adding/removing periodic service requests - timed triggers.  
Now serafena has become the first tool I turn to when I need something to be done which involves other hosts. Many small things which I postponed are now handled nicely. For example, the versions of openvpn for ARM tend to stop talking through the tunnel once every so often. Reloading openvpn is the workaround. Detection of malfunction is done through keep-alive ping - but what, if the cause of failing communication is a different one? A voting system, querying other hosts, gives a pretty reliable answer. The action to take is based on that answer now.

____
biff alike
____
By now, serafena is used as the event signalling framework for a biff-and-more sort of [wallpaper plotting facility](http://scarydevilmonastery.net/desktop.png). serafena is also used for updating the button icons at bottom right in response to switch events on the power strips, as described above.
