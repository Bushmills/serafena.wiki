Copy a service handler from pool to host:

    signal host [[install]] service

planned, but not implemented yet, is the form:

    signal host install service1 service2 service3 ...

A newly installed service is still inactive ([[state]] is off), and needs to be enabled before it responds:

    signal host [[service]] name 1

The execute permission of the file is used to determine state.

It is thought of mirroring the execute permission from [[pool]] to local copy, thereby providing a mechanism to set defaults - new services can start enabled or disabled, depending on their setting in [[pool]].

Removal of an installed service handler is done with [[uninstall]].
