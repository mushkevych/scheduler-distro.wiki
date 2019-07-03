Distro utilizes Docker & Docker-Compose to simplify deployments.

1. Install OS-level dependencies:
    >    sudo apt install docker docker-compose  

1. Create volumes - filesystem locations shared between containers and the host OS  
    >    sudo mkdir --mode=777 -p /var/log/synergy-distro  

1. Provide settings_XXX.py, flow_XXX.py and context_XXX.py:
    >    cp settings_dev.py configuration/

1. Set SYN_ENVIRONMENT environment {dev|qa|prod} variable and start the distro:
    >    export SYN_ENVIRONMENT=dev; docker-compose up 

For Synergy Scheduler navigate to:  
>    http://localhost:5000/  

For RabbitMQ management console navigate to:  
>    http://localhost:15672/  
Default username/password is: `guest`/`guest`  

To attach to running MongoDB shell:
>    docker run -it --link syn-mongodb:mongo --rm mongo:3 sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT"'

for instance:
>    docker run -it --network=schedulerdistrogit_syn-network --link syn-mongodb:mongo --rm mongo:3 sh -c 'exec mongo syn-mongodb:27017'
