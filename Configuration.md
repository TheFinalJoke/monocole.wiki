# Configuration

## This is the configuration page for Monocole!

### Basics:

Linux:
The Configuration file is defaulted to /etc/monocole/monocole.yaml

For Controller: 
```
controller:
  heartbeat: 300
  poll: 600
  storage_options:
    driver: polodb
    file: /etc/hello.db
    
````