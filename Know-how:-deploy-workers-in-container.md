Synergy Scheduler and its workers are containerized in a way to utilize both Process Supervisor _and_ Container. In result, user is able to stop/start actual processes in containers via [Process Supervisor](https://github.com/mushkevych/scheduler/wiki/Synergy-Supervisor) shell or [Scheduler MX](https://github.com/mushkevych/scheduler/wiki/SchedulerMX).

There are two ways a workers can be deployed:
* one or more workers per single container 
* one or more workers per multiple containers

### One Or More Workers Per Single Container

Follow [instructions](https://github.com/mushkevych/scheduler/wiki/Know-how:-add-a-new-tree-and-worker-to-the-Timetable) to enlist a worker in the **context.py**.  
Notice that **present_on_boxes** now identifies the docker container. Let's assign it to **z**:  
`present_on_boxes=['z']`:

```python
process_context = {
...
PROCESS_Z: _process_context_entry(
    process_name=PROCESS_Z,
    classname='workers.process_z_module.ProcessZ.start',
    token=TOKEN_Z,
    time_qualifier=QUALIFIER_DAILY,
    state_machine_name=STATE_MACHINE_CONTINUOUS,
    blocking_type=BLOCKING_NORMAL,
    trigger_frequency='every 60',
    present_on_boxes=['z']),
...
}
```

Copy [worker.dockerfile](https://github.com/mushkevych/scheduler-distro/blob/master/scripts/worker.dockerfile) to `scripts/z.dockerfile` and replace **CMD** with: `CMD ["z", "Supervisor"]`:

```dockerfile
# synergy-base is build from base.dockerfile
FROM synergy-base:0.1

# set BoxID to *z* and start Supervisor daemon
ENTRYPOINT ["/opt/synergy-distro/scripts/entrypoint.sh"]
CMD ["z", "Supervisor"]
```

Register it with the docker-compose.yml:  
```yaml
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