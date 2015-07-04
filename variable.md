> signal _host_ **[[variable]]**  
> signal _host_ **[[variable]]** _name_  
> signal _host_ **[[variable]]** _name_ **=**  
> signal _host_ **[[variable]]** _name_ **=** _value_  
> signal _host_ **[[variable]]** _name_ **=** _value1 value2 value3 ..._  
> signal _host_ **[[variable]]** _name_ **=** _"value1 value2 value3 ..."_  

Variables are stored in a file, which is sourced by the [[dispatch]] script. Therefore, variables can supersede some which affect operation. 

This is the case with variables [[logging]], [[warnings]] and [[errors]]. By default, service requests are logged, as that helps debugging and diagnosis, while errors result in displaying the offending file, with the line causing the error especially marked, only in case of fatal errors (errors=1). Error display of source lines can be disabled completely, or turned on for nonfatal errors too. By being able to signal to individual host (or to all hosts) the type of error response, better environmental control during debugging sessions can be exerted.
