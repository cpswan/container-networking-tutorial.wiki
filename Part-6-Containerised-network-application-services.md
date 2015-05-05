## Run Network App Svcs

### Run container with HAProxy and Nginx:

    NAS=$(sudo docker run -d -p 80:80 -p 443:443 \
     -p 4433:4433 cpswan/net-app-svcs)

### Add another HelloWorld for it to load balance over

    sudo pipework ovsbr0 $(sudo docker run --net=none \
     -d adejonge/helloworld) 192.168.2.3/24

### Add the NAS container to the OVS bridge

    sudo pipework ovsbr0 $NAS 192.168.2.4/24

## Open up AWS Security Groups

1) Return to [console.aws.amazon.com](http://console.aws.amazon.com)

2) Click on `Security Groups`, `launch-wizard-1`, `inbound`, `Edit`

3) Add HTTP, HTTPS and Custom TCP Rule for 4433

4) `Save`

## Load balancer in action

Browse to [http://public_ip](http://public_ip)

Browse to [http://public_ip/haproxy?stats](http://public_ip/haproxy?stats) and signin with:

* Username: 	`us3r`
* Password: 	`pa55Word`

## TLS termination in action

Browse to [https://public_ip](https://public_ip)

Accept browser security warnings

Bring up certificate information

## WAF in action

Browse to [https://public_ip:4433](https://public_ip:4433)

Accept browser security warnings

Browse to [https://public_dns_address:4433](https://public_dns_address:4433)

## Take a look at config

### Get a shell on the NAS container

    sudo docker exec -it $NAS bash

### Inspect HAProxy config

    more /etc/haproxy/haproxy.cfg

### Inspect Nginx config

    more /etc/nginx/nginx.conf

Source code is at [is.gd/onugnas](http://is.gd/onugnas) full URL is https://github.com/cpswan/dockerfiles/tree/master/net-app-svcs
