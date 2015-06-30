> signal _host_ **[[service]]** _service_  
> signal _host_ **[[service]]** _service_ 0  
> signal _host_ **[[service]]** _service_ 1  

planned to change to:
> signal _host_ **[[service]]** **enable** _service_  
> signal _host_ **[[service]]** **disable** _service_  
> signal _host_ **[[service]]** **state** _service_  

for better consistency with:
> signal _host_ **[[service]]** **version** _service_  
> signal _host_ **[[service]]** **version** _service_  _stamp_  
> signal _host_ **[[service]]** **futureextension** _args_  
