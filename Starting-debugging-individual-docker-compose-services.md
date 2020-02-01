Following commands allow to start docker-compose services and attach to their **bash** terminal.  
Flag **--rm** ensures that containers are removed after the session ends.

* generic Synergy-base  
`export SYN_ENVIRONMENT=dev; docker-compose run --rm synergy-base /bin/bash`

* Scheduler  
`export SYN_ENVIRONMENT=dev; docker-compose run --rm --entrypoint=/bin/bash synergy-scheduler`

* Workers  
`export SYN_ENVIRONMENT=dev; docker-compose run --rm --entrypoint=/bin/bash synergy-workers`
