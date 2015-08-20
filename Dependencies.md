core functionality is built around these programs:
* [bash](https://www.gnu.org/software/bash/)
* [xinetd](https://github.com/xinetd-org/xinetd)
* [netcat](http://sourceforge.net/projects/netcat/)

some services require additional but common tools:
* [[touch]]  service group manages its database as subdirectories with empty files as members 
* [[grep]] not used much. service help searches for @HELP and @TODO tags.
* [[sed]]
* [[awk]] (actually, only the **[[status]]** and **[[power]]** services uses [[awk]] now)
* [[fmt]] used for removal of line breaks
* [[stat]] mostly used by services service and update, for file time stamp reading
* [[fping]] enable service group, subcommand dead, to check whether hosts are alive (dead) 

Participating hosts are now all running under Linux. There are now 6 hosts, operating under these Linux distributions:
* Debian
* Cubian
* Bananian
* Raspbian
* OpenWRT (Barrier Breaker)
* Ubuntu
* Android (CyanogenMod 12) is starting to show life signs, through the busybox-provided inetd. For sending service requests, I use the Send/Expect plugin for Tasker with Automagic (Automagic and Tasker share the same API towards plugins, as result can plugins runs with either automation solution - but Automagic is eminently more scriptable than Tasker, allowing control solutions of a complexity virtually unthinkable of with Tasker) 

As Android comes with inetd (at least, CyanogenMod does), and bash is readily available for many devices, Android based gadgets ought to be able to participate too.
For sending text messages to ports and reading replies, the tasker plugin Send/Expect can be used. I run it from Automagic app, which supports the same API as tasker, and is therefore compatible with the plugins written for tasker. 
