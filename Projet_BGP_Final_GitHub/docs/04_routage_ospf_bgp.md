# 04 — Routage OSPF et BGP

## OSPF

OSPF est configuré uniquement dans l’AS100 entre R1 et R2.

Résultat attendu :

```text
State FULL
```

## eBGP

Sessions externes :

```text
R1  AS100 ↔ ISP-A AS200
R2  AS100 ↔ ISP-B AS300
```

## iBGP

Session interne entre R1 et R2 :

```text
R1 Loopback0 1.1.1.1 ↔ R2 Loopback0 2.2.2.2
```

`next-hop-self` est utilisé pour éviter les next-hop injoignables.
