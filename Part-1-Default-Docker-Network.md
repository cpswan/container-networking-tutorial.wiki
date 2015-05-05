## Launch an Instance

1. Go to [console.aws.amazon.com](http://console.aws.amazon.com)
2. Sign in with your AWS account
3. Select `EC2`
4. Click on `Launch Instance`
5. Choose `Ubuntu Server 14.04 LTS (HVM)`
6. t2.micro is fine, click `Review and Launch`
7. `Launch` the instance choosing the key created earlier then `view instances` to see the public and private IPs

## Connect on SSH

### Connect
    ssh -i my_key.pem ubuntu@public.ip

### Show host IPs
    ip addr

### Look at NAT rules
    sudo iptables -t nat -L -n

## Install Docker and inspect network

### Install Docker
    wget -qO- https://get.docker.com/ | sh

### Show host IPs
    ip addr

The docker0 bridge should now be visible with its default IP of 172.17.42.1/16

### Look at NAT rules
    sudo iptables -t nat -L -n

A number of rules have been added during the Docker install, most notably MASQUERADE for 172.17.0.0/16

## Start a container and inspect network

###Start container

    CON1=$(sudo docker run -d cpswan/hello_onug)

###Get IP

    CON1IP=$(sudo docker inspect --format='{{.NetworkSettings.IPAddress}}' $CON1)

###Show IP and use it

    echo $CON1IP && curl $CON1IP:8080

##Start 2nd container and inspect network

###Start container

    CON2=$(sudo docker run -d -p 8080 cpswan/hello_onug)

###Connect to the container

    curl localhost:8080

##Take another look at the host network

###Show IPs

    ip addr

### Look at NAT rules
    sudo iptables -t nat -L -n
