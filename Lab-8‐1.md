## OSPF Configuration

### Steps (In General Config)

1. router ospf 1 - _creates OSPF instance_
2. log-adjacency-changes - _tells OSPF instance to log changes on adjacent routers_
3. area 0 authentication message-digest - _configures authentication for area of OSPF (in this case 0)_
4. network x.x.x.x 0.0.x.x area 0 - _configures network for OSPF_

### Steps (In Interface Config)

1. ip ospf authentication message-digest - _configures authentication for interface_
2. ip ospf message-digest-key 1 md5 test3 - _configures authentication key for communications_