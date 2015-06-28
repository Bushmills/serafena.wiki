planned, not implemented yet:

    signal host group
    signal host group name
    signal host group name host1 host2 host3 ...

Meant to manage named host groups, such as "all", "lan" or "webservers".

Names can be used instead of "host", possible in the form of @group, to signal service requests to a subset of all hosts. 

Resulting command could then look like:

    signal @webservers status

As storage back-end, [[variable]] service may be ideal.
