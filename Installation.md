Distro utilizes Docker & Docker-Compose to simplify deployments.

1. Install OS-level dependencies:
    >     sudo apt install docker docker-compose  

1. Create volumes - filesystem locations shared between containers and the host OS  
    >    sudo mkdir --mode=777 -p /var/log/synergy-scheduler  

1. Start the distro  
    >    docker-compose up  

For Synergy Scheduler navigate to:  
>    http://localhost:5000/  

For RabbitMQ management console navigate to:  
>    http://localhost:15672/  
Default username/password is: `guest`/`guest`  

To run MongoDB shell:
>    docker run -it --link syn-mongo:mongo --rm mongo:3 sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT"'
