# Configuration

## This is the configuration page for Monocole!

### Basics:

Linux:
The Configuration file is defaulted to /etc/monocole/monocole.yaml

For Controller: 
Base Controller with No remote DB Storage Option
```
controller:
  heartbeat: 300
  poll: 600
  storage_options:
    driver: polodb
    file: /etc/hello.db
```

Controller with Cassandra:
```
controller:
  heartbeat: 300
  poll: 600
  storage_options:
    driver: cassandra
    cassandra_options:
      replication: "SimpleStrategy"
      passwd: "pass"
      user: "user"
      replication_factor: 3,
      db_server: "192.168.0.0"
```