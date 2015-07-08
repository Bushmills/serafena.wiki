This is work in progress, and details of the process may still change.  
Here is what is supposed to happen, as currently planned and partially implemented:

* **[[connect]]**
 * a servicebroker receives information, that a host wishes to connect.
 * host is asked to **[[update]]** its services. This verifies that host speaks serafenish.
 * **[[group]]** all is updated, and host receives a **[[welcome]]**
* **[[welcome]]**
 * sent to the joining host, it can now ask for custom introductory actions. The **[[welcome]]** service handler tries to source a file /etc/serafena.welcome for that purpose. Consider this a configuration file. 
 * this file contains also instructions to servicebroker, how those custom actions can be undone again, when the host parts, formulated as a **[[lost]]** service request to servicebroker, with the required actions as arguments.
* **[[lost]]**
 * service request on servicebroker receives and stores those for the connecting host.
* be a valued member of the host community 
* **[[disconnect]]**
 * servicebroker receives a service request to **[[disconnect]]** a host
 * that host is removed from **[[group]]** all
 * actions sent by that host through the **[[lost]]** service request are executed
 * and removed

The log, taken from servicebroker, when host banana boots, looks like this:
![host joining session log](http://scarydevilmonastery.net/lost.png)
