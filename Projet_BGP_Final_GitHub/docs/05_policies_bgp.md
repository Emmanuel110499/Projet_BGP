# 05 — Politiques BGP

![Politiques BGP](../assets/diagrams/politiques_bgp.png)

## LOCAL_PREF

Objectif : privilégier ISP-A pour le trafic sortant.

```text
LOCAL_PREF = 200 pour ISP-A
LOCAL_PREF = 100 pour ISP-B
```

## AS_PATH Prepending

Objectif : rendre le chemin via ISP-B moins attractif pour le trafic entrant.

```text
AS_PATH vu par ISP-B : 100 100 100 100
```

## Prefix-list

Objectif : ne pas réannoncer des routes apprises depuis les ISP.

Préfixes autorisés :

```text
192.168.10.0/24
192.168.20.0/24
```

## Anti-hijack

Objectif : bloquer un préfixe frauduleux `172.16.1.0/24` annoncé par ISP-B.
