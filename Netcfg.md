# Basics
| IP | Meaning | Usual name |
|-----------|---------| --------|
| 127.0.0.1 | Loopback address, primarly for debugging and connecting to local servers | localhost |
| 127.0.1.1 | Mapping of hostname to IP in case network is not available. For systems with permanent IP, permanent IP should be used instead of 127.0.1.1 | `$(hostname)` |

To get/set system name use: `hostname`  
To get DNS domain name use: `dnsdomainname`

To set DNS domain name (or rather _FQDN_: Fully Qualified Domain Name, which consists of hostname concatenated with domain name) use fqdn aliases for 127.0.1.1 in `/etc/hosts` (e.g. `127.0.1.1 myhostname.my.domain.com myhostname`). Setting DNS domain may cause troubles in case of multi-interface nodes.

## Routing table
`ip route show` will display current routing table. Example output:
```
root@vm1:~# ip r s
default via 192.168.1.1 dev ens3 
10.244.0.0/24 dev cni0 proto kernel scope link src 10.244.0.1 
10.244.1.0/24 via 10.244.1.0 dev flannel.1 onlink 
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown 
192.168.1.0/24 dev ens3 proto kernel scope link src 192.168.1.106 
```
Dissection:
`default` equals to `0.0.0.0/0`  
`dev <interface>` denotes to which interface given route is pinned  
`via <IP>` next hop, may depend on route type
`src <IP>` source address to prefer when using route  
`proto` how the route was installed

|proto|info|
|-|-|
|`redirect`|installed due to ICMP redirect|
|`kernel`|installed by the kernel during autoconfiguration|
|`boot`|installed during the bootup sequence|
|`static`|installed by administrator|
|`ra`|installed by Router Discovery Protocol|

`scope` determines how _valid_ given address is, if not present then `global` is assumed

|scope|info|
|-|-|
|`global`|valid everywhere|
|`site`|valid only within given site (IPv6)|
|`link`|valid only for given device|
|`host`|valid only within host, not routable|

# Debian-based OSes net config
Static network configuration in `/etc/network/interfaces`:
```
auto eth0
iface eth0 inet static
    address 192.0.2.7
    netmask 255.255.255.0
    gateway 192.0.2.254
```
DNS servers IP addresses reside in `/etc/resolv.conf`

## Usage of NetworkManager
NetworkManager can read `/etc/network/interfaces` file if configured to do so via `/etc/NetworkManager/NetworkManager.conf`
```
[ifupdown]
managed=true
```
To disable NetworkManager for given interface:
```
[main]
plugins=ifupdown,keyfile

[ifupdown]
managed=true

#this section allows network manager to stop managing specified interface
[keyfile]
unmanaged-devices=mac:aa:bb:cc:dd:ee:ff
```
# References
 1. [Debian network configuration](https://wiki.debian.org/NetworkConfiguration)

