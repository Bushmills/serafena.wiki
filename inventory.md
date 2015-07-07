> signal **@servicebroker** **[[inventory]]**  
> signal **@servicebroker** **[[inventory]]** _host_  
> signal **@servicebroker** **[[inventory]]** _host1 host2 host3 ..._  

This is the first service offering [[facette]]s. The other facettes of **[[inventory]]** are **[[provider]]**, **[[delegate]]**, **[[connect]]** and **[[disconnect]]**.

A service broker knows the services offered by individual hosts. It can tell other hosts about those, or forward service requests to suitable hosts.  
It has also provisions to rebuild that information base, but intended operation is that hosts inform about updates the moment they occur.  
The **[[inventory]]** service builds that information base.  

A servicebroker is not _per se_ needed: a host can alternatively broadcast a request who offers specific services. But this doesn't scale well with an increasing number of hosts. A servicebroker is capable of providing the same answer, without the need to ask every host right then.
