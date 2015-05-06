## Launch another instance

1) Return to [console.aws.amazon.com](http://console.aws.amazon.com)

2) Right click on existing instance and `Launch More Like This`

3) `Launch`

4) `View Instances` and get IP addresses

> Alternatively launch `ami-90190cf8` and skip over the install steps for the second instance

## Install Docker and Pipework on 2nd instance

### Connect:

    ssh -i my_key.pem ubuntu@public_ip

### Install Docker

    wget -qO- https://get.docker.com/ | sh

### Install Pipework

    sudo wget http://is.gd/onugpw -O /usr/bin/pipework
    sudo chmod +x /usr/bin/pipework

## Install OVS on both instances

### Install OVS

    sudo apt-get install -y openvswitch-switch

> This will still need to be done on instance 1 if instance 2 was launched from the bundled AMI

## Connect instances together via OVS

### On first instance

    sudo ovs-vsctl add-br ovsbr0
    sudo ovs-vsctl add-port ovsbr0 gre1 -- set interface \
     gre1 type=gre options:remote_ip=private_IP_instance2

This creates one end of a GRE tunnel

### On second instance

    sudo ovs-vsctl add-br ovsbr0
    sudo ovs-vsctl add-port ovsbr0 gre2 -- set interface \
     gre2 type=gre options:remote_ip=private_IP_instance1

Completes the GRE tunnel

## Test connectivity between VMs

### On second instance

    sudo pipework ovsbr0 $(sudo docker run --net=none \
     -d cpswan/hello_onug) 192.168.2.2/24

### On first instance

    CON1=$(sudo docker run --net=none -d cpswan/todomvc.mysql)
    sudo pipework ovsbr0 $CON1 192.168.2.1/24
    sudo docker exec -it $CON1 bash

In the container

    curl 192.168.2.2:8080
    exit