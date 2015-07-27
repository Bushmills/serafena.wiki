    l@odroid:~$ sl help service
    signal host service list
    signal host service list name [name [name [...]]]
    signal host service state
    signal host service state name [name [name [...]]]
    signal host service stamp
    signal host service stamp name [name [name [...]]]
    signal host service provider
    signal host service provider name [name [name [...]]]
    signal host service cat name [name [name [...]]]
    signal host service enable name [name [name [...]]]
    signal host service disable name [name [name [...]]]
    signal host service uninstall name [name [name [...]]]
    signal host service install name [name [name [...]]]
    list, state and stamp are similar, but differing in displayed column order
    this is meant to ease parsing the output. general rule is:
    the column giving the subcommand its is first. hostname is third. rest fall into place.
