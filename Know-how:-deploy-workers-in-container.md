Synergy Scheduler and its workers are containerized in a way to utilize both Process Supervisor _and_ Container. In result, user is able to stop/start actual processes in containers via [Process Supervisor](https://github.com/mushkevych/scheduler/wiki/Synergy-Supervisor) shell or Scheduler MX.

There are two ways a process can be deployed:
* one or more processes per single container 
* one or more processes per multiple containers

### One Or More Processes Per Container

After adding your process, register it at the **context** as described [here](https://github.com/mushkevych/scheduler/wiki/Know-how:-add-a-new-tree-and-process-to-the-Timetable).  
Notice that **present_on_boxes** now identifies the docker container. Let's assign it to **z**:  
```present_on_boxes=['z']```  
Let's build it!  

Copy [worker.dockerfile](https://github.com/mushkevych/scheduler-distro/blob/master/scripts/worker.dockerfile) to `scripts/z.dockerfile` and replace **CMD** with: `CMD ["z", "Supervisor"]`

Register it with the docker-compose.yml:  
```
  worker-z:
    # spawn worker Z in the Z container.
    container_name: worker-z
    build:
      context: .
      dockerfile: scripts/z.dockerfile
    networks:
      - syn-network
    restart: "unless-stopped"
    depends_on:
      - syn-mongodb
      - syn-rabbitmq-config
```

Done! The only thing you need to do start the containers: `docker-compose build up -d`

### One Or More Processes Per Container
TBD