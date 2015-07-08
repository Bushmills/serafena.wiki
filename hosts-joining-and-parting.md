This is work in progress, and details of the process may still change.  
Here is what is supposed to happen, as currently planned and partially implemented:

* **[[connect]]**
 * a servicebroker receives information, that a host wishes to connect.
 * @all group is updated, and host receives a **[[welcome]]** 
* **[[welcome]]**
 * sent to the connecting host, it now knows that it can ask for custom actions.
 * it gives servicebroker information, how those custom actions can be undone, when the host drops out again, by sending a **[[lost]]** service request to servicebroker, with the required actions as arguments.
* **[[lost]]**
 * service request on servicebroker receives and stores those for the connecting host.
* be a valued member of the host community 
* **[[disconnect]]**
 * service broker receives a service request to **[[disconnect]]** a host
 * that host is removed from **[[group]]** all
 * actions sent by that host through the **[[lost]]** service request are executed
 * and removed
