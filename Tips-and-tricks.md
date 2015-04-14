## Restarting a service
This can be done via `invoke-rc.d` or by directly using the matching service script:

    invoke-rc.d <service> restart
    /etc/init.d/<service> restart 

## Bringing a network interface up and down
    ip link set dev <interface> up
    ip link set dev <interface> down
