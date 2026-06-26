# Commandes de configuration principales

## R1

```cisco
enable
configure terminal
hostname R1

interface FastEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
exit

interface FastEthernet1/0
 ip address 10.0.1.1 255.255.255.252
 no shutdown
exit

interface Loopback0
 ip address 1.1.1.1 255.255.255.255
exit

interface Loopback1
 ip address 192.168.10.1 255.255.255.0
exit

router ospf 1
 router-id 1.1.1.1
 network 10.0.1.0 0.0.0.3 area 0
 network 1.1.1.1 0.0.0.0 area 0
 network 192.168.10.0 0.0.0.255 area 0
exit

router bgp 100
 bgp router-id 1.1.1.1
 neighbor 10.0.12.2 remote-as 200
 neighbor 10.0.12.2 description Vers_ISP-A
 neighbor 2.2.2.2 remote-as 100
 neighbor 2.2.2.2 update-source Loopback0
 neighbor 2.2.2.2 next-hop-self
 network 192.168.10.0 mask 255.255.255.0
exit
```

## R2

```cisco
enable
configure terminal
hostname R2

interface FastEthernet0/0
 ip address 10.0.23.1 255.255.255.252
 no shutdown
exit

interface FastEthernet1/0
 ip address 10.0.1.2 255.255.255.252
 no shutdown
exit

interface Loopback0
 ip address 2.2.2.2 255.255.255.255
exit

interface Loopback1
 ip address 192.168.20.1 255.255.255.0
exit

router ospf 1
 router-id 2.2.2.2
 network 10.0.1.0 0.0.0.3 area 0
 network 2.2.2.2 0.0.0.0 area 0
 network 192.168.20.0 0.0.0.255 area 0
exit

router bgp 100
 bgp router-id 2.2.2.2
 neighbor 10.0.23.2 remote-as 300
 neighbor 10.0.23.2 description Vers_ISP-B
 neighbor 1.1.1.1 remote-as 100
 neighbor 1.1.1.1 update-source Loopback0
 neighbor 1.1.1.1 next-hop-self
 network 192.168.20.0 mask 255.255.255.0
exit
```

## ISP-A

```cisco
hostname ISP-A
interface FastEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
exit
interface Loopback0
 ip address 3.3.3.3 255.255.255.255
exit
interface Loopback1
 ip address 172.16.0.1 255.255.0.0
exit
router bgp 200
 bgp router-id 3.3.3.3
 neighbor 10.0.12.1 remote-as 100
 network 172.16.0.0 mask 255.255.0.0
exit
```

## ISP-B

```cisco
hostname ISP-B
interface FastEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
exit
interface Loopback0
 ip address 4.4.4.4 255.255.255.255
exit
interface Loopback1
 ip address 172.17.0.1 255.255.0.0
exit
router bgp 300
 bgp router-id 4.4.4.4
 neighbor 10.0.23.1 remote-as 100
 network 172.17.0.0 mask 255.255.0.0
exit
```
