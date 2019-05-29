## Server Side

    # Open 5201 which is default port to accept connections
    vim /etc/sysconfig/iptables
    firewall-cmd --add-port=5201/tcp --permanent

    # start the server
    iperf3 -s

## Client Side

    # send 
    iperf3 -c <ip>