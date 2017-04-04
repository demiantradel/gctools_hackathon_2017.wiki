# How to get the information needed to draw the architecture
* List docker system information `docker system info`, `docker info`
* List all nodes `docker-machine ls`
* List all nodes in a swarm `docker node ls`
* docker node inspect (find node labels, role, volume info) ` docker node inspect self --pretty` 
* Find IP address of a node in a cluster: `docker-machine inspect prod-node-1`
* List services running on a node.
    * `eval $(docker-machine env prod-node-1)`
    *  `docker service ls`
* List the all processes inside a service.
    * `docker service ps jenkins`
* List all networks `docker network ls`
* Get an instance’s image name `docker inspect --format='{{.Container.Spec.Image}}' $INSTANCE_ID`
* Get an instance’s log path `docker inspect --format='{{range .NetworkSettings.Networks}}{{.MacAddress}}{{end}}' $INSTANCE_ID`
* Find a specific port mapping `docker inspect --format='{{(index (index .NetworkSettings.Ports "8787/tcp") 0).HostPort}}' $INSTANCE_ID`
* List nodes of a current label type`docker node ps -f "label=prod" `
