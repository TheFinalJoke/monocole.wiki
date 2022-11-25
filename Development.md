# This is the Local Development

# Dev Containers 
# Recommended
## Build Cassandra Docker Container
Cassandra is a NoSQL database that logs all the data from all the Servers. You can run a local container or install Cassandra on a remote server. Make sure port 9042 is exposed. 
You can run the docker container:
```
docker run -itd \
--name cassandra-test \
-p 9042:9042 \
--network cassandra-net-test cassandra:latest
```
If you want to run a chSql terminal at the same time:
```
docker run -it \
--network cassandra-test \
--rm cassandra cqlsh $remote-host
```
> Note: Will have to install Docker on any machine. These Docker runs local or remote containers. This is running on VSCode

