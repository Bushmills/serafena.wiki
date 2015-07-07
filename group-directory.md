The directory, named after a group, where service **[[group]]** stores group members.  
[group directories] (group directory) are subdirectories of the directory, specified by the variable $groups.

Query all hosts for the location of [group directories] (group directory):

    signal @all x 'echo $groups'
