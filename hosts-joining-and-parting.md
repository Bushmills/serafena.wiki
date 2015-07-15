This is work in progress, and details of the process may still change.  
Here is what is supposed to happen, as currently planned and partially implemented (actually, this is what has been implemented and happens as described here):

* **[[connect]]**
 * a servicebroker receives information, that a host wishes to connect.
    * a connect request for a host can come from different sources, such as dhcp servers, vpn servers, or from the host itself.
    * serafena is tolerant against more than one connect requests for the same host. Requests other than the first will be ignored. There must be a disconnect request before a new connect request is answered to.
 * host is asked to **[[update]]** its services. This verifies that host speaks serafenish.
 * **[[group]]** all is updated, and host receives a **[[welcome]]**
* **[[welcome]]**
 * sent to the joining host, it can now ask for custom introductory actions. The [standard **welcome** service handler](https://github.com/Bushmills/serafena/blob/master/signal.handler/service_welcome) tries to source a file /etc/serafena.welcome for that purpose. Consider this a configuration file. 
 * this file contains also instructions to servicebroker, how those custom actions can be undone again, when the host parts, formulated as a **[[testament]]** service request to servicebroker, with the disconnect actions as arguments.
* **[[testament]]**
 * service request on servicebroker receives and stores those for the connecting host.
 * multiple testaments are allowed, and will be appended to already deposited testaments
* be a valued member of the host community 
* **[[disconnect]]**
 * servicebroker receives a service request to **[[disconnect]]** a host
 * that host is removed from **[[group]]** all
 * actions sent by that host through the **[[testament]]** service request are executed
 * and removed

