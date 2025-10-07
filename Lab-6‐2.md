# Important Commands
* "ip nat inside/outside" for inside/outside ports
* "ip nat pool "name" "ip" "ip" netmask "netmask"" for setting ip pool
* "access-list 1 permit 192.168.0.0 0.0.0.255" to say which internal ips can use PAT
* "up nat inside source list 1 pool test overload" sets ip pool and allows 64,000 clients