> signal _host_ **[[service]]**  
> signal _host_ **[[service]]** **state**  
> signal _host_ **[[service]]** **state** _service_  
> signal _host_ **[[service]]** **stamp**  
> signal _host_ **[[service]]** **stamp** _service_  
> signal _host_ **[[service]]** **provider**  
> signal _host_ **[[service]]** **provider** _service_  
> signal _host_ **[[service]]** **list**  
> signal _host_ **[[service]]** **list** _service_  
> signal _host_ **[[service]]** **cat** _service_  
> signal _host_ **[[service]]** **install** _service_  
> signal _host_ **[[service]]** **uninstall** _service_  
> signal _host_ **[[service]]** **enable** _service_  
> signal _host_ **[[service]]** **disable** _service_  

_service_ can also be a space seperated list of services

**state**, **stamp**, **provider** and **list** are very similar, only differing in the order of displayed columns.  
As general rule: the name of the subcommand determines the contents of first column, hostname shows in column 3. Rest falls into place.  **provider** puts hostname into first column.
This is meant to simplify output parsing.

**install** fetches a service from pool, it must still be **enable**d to become executable.  
**cat** is meant to support interactive extrospective service access in heterogeneous service provisioning environments. Which is another way of saying that it may be superfluous, but will be around as long as it doesn't hurt.

