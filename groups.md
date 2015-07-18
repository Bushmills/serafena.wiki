managed by service **[[group]]**  

**[[group]]s** are named host lists. By use of a group, through its name, the hosts which are members of that **[[group]]** are referred to.  

Two forms of specifying a group exist.  
Refer to all hosts in a group:  
> signal @group _service_ _args_

Refer to one (arbitrary) host in a group:  
> signal :group _service_ _args_

Output may look like:

    bushmills@odroid$ signal @all hostname
    odroid
    buffalo
    cubie
    banana
    radxa
    vpn
    raspberry
    
    bushmills@odroid$ signal :all hostname
    banana


A special type of groups are [[pretend group]]s: The members of pretend groups are determined algorithmically. Oher than that, their use is identical.
