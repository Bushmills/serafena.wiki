As there's no authentication, getting requests sent across the net, and replies returned doesn't take a lot of time. A few examples, commands and times measured shown, but actual output removed - as that can be thousands of lines - follow:

    time signal all x 'echo {0..1000}'
    real    0m0.299s
    user    0m0.040s
    sys     0m0.200s

Given times for updates are still based on old service. New service knows time of last update, and can focus on those services changed since that time, which speeds up update considerably.

    time signal all update
    real    0m2.032s
    user    0m0.075s
    sys     0m0.185s

ask localhost to query 21 times a service broker for a list of hosts answering update requests:

    time for i in {0..20}; do signal localhost provider update; done
    real    0m1.153s
    user    0m0.025s
    sys     0m0.080s


    time signal all x date
    real    0m0.228s
    user    0m0.030s
    sys     0m0.140s

Consider that lap time can only be taken after the last - slowest - host has replied. Which is presumably the 700 MHz clock ARMv6 based Raspberry - though other systems have their cpufreq governors scale clock, and idle at commonly very low clocks (51 MHz in case of cubie), while raspberry can only run at nominal clock all the time.