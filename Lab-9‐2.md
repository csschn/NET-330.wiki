## Configuring BGP

### Steps (In General Config)
1. router bgp x - _initializes bgp instance with ID x_
2. bgp log-neighbor-changes - _logs changes to bgp on adjacent routers_
3. no synchronization
4. neighbor x.x.x.x remote-as x - _defines neighbor bgp_
5. network x.x.x.x mask x.x.x.x - _defines connected networks_