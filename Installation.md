Distro utilizes Docker & Docker-Compose.

1. Install OS-level dependencies:
    >    sudo apt install docker docker-compose  

1. Build the environment:
    >    docker-compose build

1. Define environment {dev|qa|prod} and start the distro:
    >    ./scripts/tmux-distro-up.sh dev

For Synergy Scheduler navigate to:  
>    http://localhost:5000/  

For RabbitMQ management console navigate to:  
>    http://localhost:15672/  
Default username/password is: `guest`/`guest`  

To attach to the TMUX session:
>    tmux attach -t distro

To detach from withing the TMUX session:
>    ctrl+b d
