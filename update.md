> signal _host_ **[[update]]**  
> signal **@group** **[[update]]**
> signal _host_ **[[update]]** **force**  
> signal **@group** **[[update]]** **force**  
> signal _host_ **[[update]]**  **pretend**  
> signal **@group** **[[update]]** **pretend**  

signal a request to host for checking its installed service handlers against those available on [[pool]], and replace the [[update]]d service handlers, by transferring from [[pool]] and installing on host.

**force** instructs update to ignore time of last update, and replace all installed service handlers from pool.

**pretend** shows the effects of running an update, without actually changing anything.

maybe the forms:  
> signal _host_ **[[update]]** _service_  
> signal _host_ **[[update]]** _service1 service2 service3 ..._

could be added, though it remains doubtful whether those would be of any use, rather than merely complicating matters. After all, an [[update]] is meant for helping to run identical versions of services, not to allow selectively updating some, and not updating other services.

To get a specific version of a service, the **[[service]]** service may be extended:  
> signal _host_ **[[service]]** **version** _service stamp_  
