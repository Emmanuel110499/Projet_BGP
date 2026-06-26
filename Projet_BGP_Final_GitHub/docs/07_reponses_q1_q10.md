# 07 — Réponses aux questions Q1 à Q10

## Q1

L’adjacence OSPF entre R1 et R2 est en état **FULL**.  
Sur R1, le Router-ID du voisin est **2.2.2.2**.  
Sur R2, le Router-ID du voisin est **1.1.1.1**.

## Q2

Sur R1, `show ip bgp summary` affiche deux voisins :

- `2.2.2.2` : voisin iBGP ;
- `10.0.12.2` : voisin eBGP ISP-A.

R1 reçoit **1 préfixe** de ISP-A.

## Q3

Pour `172.17.0.0/16`, R1 affiche :

```text
*>i 172.17.0.0    2.2.2.2    100    0    300 i
```

AS_PATH : **300**.  
Cela signifie que le préfixe provient de l’AS300, donc de ISP-B.

## Q4

Sans `next-hop-self`, R2 aurait reçu le next-hop original `10.0.12.2` pour joindre `172.16.0.0/16`.  
Comme R2 ne connaît pas directement ce next-hop, la route aurait été inutilisable.

## Q5

Les routes reçues de ISP-A ont un **LOCAL_PREF de 200**.  
Les routes reçues via iBGP depuis R2 ont un **LOCAL_PREF de 100**.

## Q6

ISP-B voit pour `192.168.20.0/24` :

```text
100 100 100 100
```

L’AS100 apparaît **4 fois**.

## Q7

R1 annonce à ISP-A uniquement :

```text
192.168.10.0/24
192.168.20.0/24
```

Sans prefix-list, R1 pourrait réannoncer des routes apprises depuis ISP-B et transformer AS100 en réseau de transit non voulu.

## Q8

La convergence a duré environ **2 minutes** dans le test.  
Ce délai peut être long pour une entreprise.  
Il peut être amélioré avec BFD, des timers BGP plus courts ou une supervision de lien plus rapide.

## Q9

Le préfixe `/24` est préféré au `/16` grâce au **longest prefix match**.  
Le mécanisme de protection recommandé est **RPKI** ou un filtrage strict de préfixes.

## Q10

Après filtrage, le préfixe hijacké n’est plus visible :

```text
% Network not in table
```

En production, le système automatisé recommandé est **RPKI**.
