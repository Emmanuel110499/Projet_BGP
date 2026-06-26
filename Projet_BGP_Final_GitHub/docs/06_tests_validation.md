# 06 — Tests et validation

## Connectivité de base

| Test | Commande | Résultat |
|---|---|---|
| R1 → ISP-A | ping 10.0.12.2 | OK |
| R1 → R2 | ping 10.0.1.2 | OK |
| R2 → ISP-B | ping 10.0.23.2 | OK |
| R2 → R1 | ping 10.0.1.1 | OK |

## OSPF

```cisco
show ip ospf neighbor
```

Résultat : voisinage en état `FULL`.

## BGP

```cisco
show ip bgp summary
show ip bgp
show ip route bgp
```

Résultat : les sessions eBGP et iBGP sont établies.

## Test de résilience

Le lien R1 ↔ ISP-A a été coupé avec :

```cisco
interface FastEthernet0/0
 shutdown
```

La session BGP avec ISP-A est passée en `Idle`, puis elle est remontée après `no shutdown`.

## Test anti-hijack

Après application du filtre :

```text
R1#show ip bgp 172.16.1.0
% Network not in table
```
