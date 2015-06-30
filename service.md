> signal _host_ **[[service]]** _name_  
> signal _host_ **[[service]]** _name_ 0  
> signal _host_ **[[service]]** _name_ 1  

planned to change to:
> signal _host_ **[[service]]** _name_  
> signal _host_ **[[service]]** **enable** _name_  
> signal _host_ **[[service]]** **disable** _name_

for better consistency with:
> signal _host_ **[[service]]** **version** _name_  
> signal _host_ **[[service]]** **version** _name_  _stamp_  
> signal _host_ **[[service]]** **futureextension** _args_  
