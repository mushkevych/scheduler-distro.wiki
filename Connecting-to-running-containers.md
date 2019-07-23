# connect to running Scheduler container:
`docker exec -it synergy-scheduler /bin/bash`

# connect to running Workers container:
`docker exec -it synergy-workers /bin/bash`

# open the mongodb shell:
`docker run -it --network=schedulerdistrogit_syn-network --link syn-mongodb:mongo --rm mongo:3 sh -c 'exec mongo syn-mongodb:27017' `