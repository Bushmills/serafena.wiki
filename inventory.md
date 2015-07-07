> signal **@servicebroker** **[[inventory]]**  
> signal **@servicebroker** **[[inventory]]** _host_  
> signal **@servicebroker** **[[inventory]]** _host1 host2 host3 ..._  

This is the first service offering [[facette]]s. The other facettes of **[[inventory]]** are **[[provider]]**, **[[delegate]]**, **[[connect]]** and **[[disconnect]]**.

A service broker knows the services offered by individual hosts. It can tell other hosts about those, or forward service requests to suitable hosts.  
It has also provisions to rebuild that information base, but intended operation is that hosts inform about updates the moment they occur.  
The **[[inventory]]** service build that information base, which is used by **[[provider]]** and **[[delegate]]** services. These three services together provide what characterises a service broker.
