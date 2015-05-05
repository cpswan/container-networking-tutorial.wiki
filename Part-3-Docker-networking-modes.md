## --net=host

### Start a container

    sudo docker run -d --net=host adejonge/helloworld

### Use it

    curl localhost:8080

## --net=container

### Start containers

    CON1=$(sudo docker run -d cpswan/todomvc.mysql)
    sudo docker run --net=container:$CON1 -d adejonge/helloworld

### Get IP, show IP and use it

    CON1IP=$(sudo docker inspect --format='{{.NetworkSettings.IPAddress}}' $CON1)
    echo $CON1IP && curl $CON1IP:8080

## --net=none

### Clear up

    sudo service docker restart

### Start container

    CON2=$(sudo docker run --net=none -d adejonge/helloworld)

### No IP!

    sudo docker inspect --format='{{.NetworkSettings.IPAddress}}' $CON2
