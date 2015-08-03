serafena: **Se**rvice **r**equest **a**rchitecture **f**or **e**asy **n**etwork **a**dministration.

Combining features of parallel host/network administration utilities, like ansible or puppet, with network port multiplexers, adding a management layer for provided services. Its purpose is signalling remote execution to participating hosts, of services which are either locally provided, pulled from a service pool, or sent along with the service request. Requests can be sent to single hosts, named groups of hosts, or all hosts.

Currently, all parts - except the few dependencies - are scripted. It is intended to keep it this way, to allow easy extending and customising. 

* [[License]]
* [[Purpose]]
* [[Terms and Concepts]]
* [[List of Services]]
* [[Dependencies]]
* [[Installation]]
* [[Examples]]

Current development environment: 4 of the 7 participating devices on display: [Odroid U3](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G138745696275), [Radxa Rock Pro](http://store.radxa.com/products/radxa-rock-pro), [Cubieboard 1](http://docs.cubieboard.org/products/start) and [Banana Pi](http://www.bananapi.org/p/product.html):  
![4 of the 7 participating devices on display](http://scarydevilmonastery.net/computer-annotated.jpg)
Missing in the picture are an [Odroid XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825), a raspberry pi (model 1, type B), glued to the door frame, with a numeric keypad on top, and a TP-link WRT3600 WLAN router running OpenWrt Barrier Breaker.  
You will be able to recognise the device in examples, as they are aptly named according their trade name: odroid, radxa, xu4, cubie, banana, raspberry and buffalo - even though the latter isn't the device it was named after any longer. There's an occasional participant by the name of aspire, but not frequently because I don't have much patience with power sapping and space consuming devices like netbooks or worse.

