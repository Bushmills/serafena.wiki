As there's no authentication, getting requests sent across the net, and replies returned doesn't take a lot of time. A few examples, commands and times measured shown, but actual output removed - as that can be thousands of lines - follow:

    time signal all x 'echo {0..1000}'
    real    0m0.299s
    user    0m0.040s
    sys     0m0.200s

    time signal all update
    real    0m2.032s
    user    0m0.075s
    sys     0m0.185s

ask localhost to query a servicebroker 21 times for a list of hosts which reply to update request:

    time for i in {0..20}; do signal localhost provider update; done
    real    0m1.153s
    user    0m0.025s
    sys     0m0.080s
