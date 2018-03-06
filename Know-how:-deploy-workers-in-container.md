Synergy Scheduler and its workers are containerized in a way to utilize both Process Supervisor _and_ Container. In result, user is able to stop/start actual processes in containers via [Process Supervisor](https://github.com/mushkevych/scheduler/wiki/Synergy-Supervisor) shell or [Scheduler MX](https://github.com/mushkevych/scheduler/wiki/SchedulerMX).

There are two ways a workers can be deployed:
* one or more workers per single container 
* one or more workers per multiple containers

### One Or More Workers Per Single Container

After adding your worker, register it at the **context** as described [here](https://github.com/mushkevych/scheduler/wiki/Know-how:-add-a-new-tree-and-process-to-the-Timetable).  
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

Done! The only thing left to do is start the containers: `docker-compose build up -d`

### One Or More Workers Per Multiple Containers

Deployment model, where the worker instance is deployed in multiple containers is currently not supported.  
Under the hood Process Supervisor stores its state in the DB, with primary key **(box_id, process_name)**. If the same process is running in multiple containers with the same **box_id** then Process Supervisor enters race condition: processes will be restarted continuously in all containers. 
Solution is to introduce dynamic **box_id**. 