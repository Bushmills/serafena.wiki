> signal _host_ **[[pool]]**  
> signal _host_ **[[pool]]** **updated** _stamp_  
> signal _host_ **[[pool]]** **cat** _service_  
> signal _host_ **[[pool]]** **installer**  
> signal _host_ **[[pool]]** **installer** **run**  


list [[services]] available from [[pool]] (for [[install]]ation or [[update]]), or transfer a [[service]], as file in reply to the request. Unless redirected to a file, it would be sent to standard output.

Service [[update]] checks locally installed [[service]] handlers against [[pool]], and transfers the updated [[services]] without interaction, and without the need to know which host services [[pool]].

_stamp_ is a time specification in epoche format


WIP  
**installer** shows some informative output how to bootstrap a serafena installation on a new host,
and provides a copy-and-paste command line for automatic installation.  
That command involves invoking **installer** **run** which for the time being gives only exemplary output for testing the installer.

considering to change

> signal _host_ **[[pool]]** **updated** _stamp_  

to

> signal _host_ **[[pool]]** **since** _stamp_  

I may add  

> signal _host_ **[[pool]]** **list** 

for better symmetry with the  **[[service]]** service

Completely off topic now:-who boggles about a construct like a **[[service]]** service, may like the case I found for the error "no error". A perfect spot for that error is in a "fix" error response. Fix opens the source file in an editor, and places the cursor on the line which caused the error. This works only if there **was** an error. In case of no error, fix reports "error: no error" :D
 
----
I'm considering to remove the installer from pool service, and make it into its own service handler.  
Mostly, because   signal @pool installer    reads somewhat easier than   signal @pool pool installer - of the questions I receive, this is one of the more frequent ones - albeit logical, it seems to be counterintuitive. It may be renamed too, to avoid mixing it up with service **[[install]]** - maybe **bootstrap** is a better choice.