# Commandes de vérification

## Interfaces

```cisco
show ip interface brief
```

## Connectivité

```cisco
ping 10.0.12.2
ping 10.0.1.2
ping 10.0.23.2
ping 10.0.1.1
```

## OSPF

```cisco
show ip ospf neighbor
show ip route ospf
```

## BGP

```cisco
show ip bgp summary
show ip bgp
show ip bgp 172.16.0.0
show ip bgp 172.17.0.0
show ip route bgp
```

## Prefix-list

```cisco
show ip prefix-list
show ip bgp neighbors 10.0.12.2 advertised-routes
show ip bgp neighbors 10.0.23.2 advertised-routes
```

## Résilience

```cisco
interface FastEthernet0/0
 shutdown
show ip bgp summary
interface FastEthernet0/0
 no shutdown
show ip bgp summary
```

## Sauvegarde

```cisco
copy running-config startup-config
show running-config
```
