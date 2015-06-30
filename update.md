> signal _host_ **[[update]]**  
> signal **all** **[[update]]**

signal a request to host for checking its installed service handlers against those available on [[pool]], and replace the [[update]]d service handlers, by transferring from [[pool]] and installing on host.

The broadcast form may possibly change to:  
> signal **@all** **[[update]]**

which maps with the planned multicast form:
> signal _@group_ **[[update]]**  

maybe the forms:  
> signal _host_ **[[update]]** _service_  
> signal _host_ **[[update]]** _service1 service2 service3 ..._

could be added, though it remains doubtful whether those would be of any use, rather than merely complicating matters. After all, an [[update]] is meant for helping to run identical versions of services, not to allow selectively updating some, and not updating other services.

To specify specific versions of services, the [[**service**]] service may be extended:  
> signal _host_ [[**service**]] **version** _service stamp_  
