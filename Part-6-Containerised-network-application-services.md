## Run Network App Svcs

### Run container with HAProxy and Nginx:

    NAS=$(sudo docker run -d -p 80:80 -p 443:443 \
     -p 4433:4433 cpswan/net-app-svcs)

### Add another Hello_ONUG for it to load balance over

    HCON=$(sudo docker run --net=none -d cpswan/hello_onug)
    sudo pipework ovsbr0 $HCON 192.168.2.3/24

### Add the NAS container to the OVS bridge

    sudo pipework ovsbr0 $NAS 192.168.2.4/24

## Open up AWS Security Groups

1) Return to [console.aws.amazon.com](http://console.aws.amazon.com)

2) Click on `Security Groups`, `launch-wizard-1`, `inbound`, `Edit`

3) Add HTTP, HTTPS and Custom TCP Rule for 4433

4) `Save`

## Load balancer in action

Browse to [http://public_ip](http://public_ip)

This will show the Hello_ONUG message

Browse to [http://public_ip/haproxy?stats](http://public_ip/haproxy?stats) and signin with:

* Username: 	`us3r`
* Password: 	`pa55Word`

This will show that both of the Hello_ONUG containers are reachable.

Stop the second container

    sudo docker stop $HCON

Refresh the status page. Then start the container again.

    sudo docker start $HCON

and refresh again. The container doesn't come back up in the load balancer, as the network connection was dropped when the container stopped. Re-establish it with:

    sudo pipework ovsbr0 $HCON 192.168.2.3/24

and refresh again to see it back online.

## TLS termination in action

Browse to [https://public_ip](https://public_ip)

Accept browser security warnings

Bring up certificate information

## WAF in action

Browse to [https://public_ip:4433](https://public_ip:4433)

Accept browser security warnings. WAF will block IP address and return 403.

Browse to [https://public_dns_address:4433](https://public_dns_address:4433)

Accept browser security warnings (again). WAF won't block a name based URL, so Hello_ONUG is displayed.

## Take a look at config

### Get a shell on the NAS container

    sudo docker exec -it $NAS bash

### Inspect HAProxy config

    more /etc/haproxy/haproxy.cfg

### Inspect Nginx config

    more /etc/nginx/nginx.conf

Source code is at [is.gd/onugnas](http://is.gd/onugnas) full URL is https://github.com/cpswan/dockerfiles/tree/master/net-app-svcs

***

### Now terminate both instances so that they're not clocking up the AWS bill.