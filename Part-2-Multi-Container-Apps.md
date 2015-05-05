## Launch a 3 tier app with links

### Create the directory for persistent data

    sudo mkdir -p /data/mysql

### Start the database

    sudo docker run -d -p 3306:3306 --name todomvc_db \
    -v /data/mysql:/var/lib/mysql cpswan/todomvc.mysql

### Start the app server

    sudo docker run -d -p 4567:4567 --name todomvc_app \
     --link todomvc_db:db cpswan/todomvc.sinatra

### Start the web server

    sudo docker run -d -p 443:443 --name todomvc_ssl \
     --link todomvc_app:app cpswan/todomvc.ssl

## Look at how the links work

### Get a shell in the app container

    sudo docker exec -it $(sudo docker ps | grep sinatra | cut -c1-12) bash

### Take a look at the app using ENV variable

    head /opt/sinatra-ToDoMVC-docker/app.rb
    exit

### Source is at

https://github.com/cpswan/sinatra-ToDoMVC/blob/docker/app.rb

## Look at how the links work pt.2

### Get a shell in the ssl container

    sudo docker exec -it $(sudo docker ps | grep ssl | cut -c1-12) bash

### ENV variable has been hard coded into config

    tail /etc/nginx/nginx.conf

### The launch script uses a template to fetch ENV vars

    cat /etc/nginx/upstream.template
    exit

### Source is at
https://github.com/cpswan/dockerToDoMVC/blob/master/NginxSSL/start_nginx.sh

## Another quick look at iptables

### Look at NAT rules

    sudo iptables -t nat -L -n

### Look at DOCKER chain

    sudo iptables -L

## Docker Compose

### Install Docker Compose

    sudo apt-get install -y python-pip
    sudo pip install -U docker-compose

### Download and view example file

    wget http://is.gd/onugdc -O docker-compose.yml
    cat docker-compose.yml

Full URL for [is.gd/onugdc](http://is.gd/onugdc) is https://raw.githubusercontent.com/cpswan/container-networking-tutorial/master/examples/docker-compose.yml

## Bring up the demo app again

### Restart Docker to clear out containers

    sudo service docker restart

### Invoke Docker compose (in background)

    sudo docker-compose up &

### List Docker processes

    sudo docker ps
