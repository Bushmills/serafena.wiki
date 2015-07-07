The directory, named after a group, where service **[[group]]** stores group members.  
[group directories] (group directory) are subdirectories of the directory, specified by the variable $groups.

Here is how and where the serafena operation

    signal @all group

gets its information from:  
Query all hosts for the location of [group directories] (group directory):

    signal @all x 'echo $groups'

look at their contents (group members):

    signal @all x 'ls -lar $groups'

that included the hidden ".pretend" files which characterise [[pretend groups]]
