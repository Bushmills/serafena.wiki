> signal _host_ **[[servicebroker]]** **inventory**  
> signal _host_ **[[servicebroker]]** **inventory** _host_  
> signal _host_ **[[servicebroker]]** **inventory** _host1 host2 host3 ..._  
> signal _host_ **[[servicebroker]]** **provider** _service_  
> signal _host_ **[[servicebroker]]** **provider** _service1 service2 service3 ..._  
> signal _host_ **[[servicebroker]]** **delegate** _service_

A service broker knows the services offered by individual hosts. It can tell other hosts about those, or forward service requests to suitable hosts.  
It has also provisions to rebuild that information base, but intended operation is that hosts inform about updates the moment they occur.  
The [[servicebroker]] service is the target of services [[provider]] and [[delegate]] - those hide the need to know which host(s) act(s) as service broker(s).

----

**[[provider]]** and **[[delegate]]** may be removed from **[[servicebroker]]** in the future. Those services effectively become the service broker then, with the only additional service needed being the rebuilding of the services database.  The need for this is slowly disappearing, the more hosts/services gain the capability to inform service broker specifically about any update, or the hint to just update base for a specific host only. Therefore, here is another service prone to undergo considerable changes.

