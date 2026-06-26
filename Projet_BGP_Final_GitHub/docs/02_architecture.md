# 02 — Architecture réseau

## Vue logique

![Architecture logique](../assets/diagrams/architecture_logique_bgp.png)

## Vue physique équivalente

![Architecture physique](../assets/diagrams/architecture_physique_equipements.png)

## Rôles

| Équipement | Rôle |
|---|---|
| R1 | Routeur edge principal de l’entreprise |
| R2 | Routeur edge secondaire de l’entreprise |
| ISP-A | Fournisseur principal |
| ISP-B | Fournisseur secondaire |

## Sessions de routage

| Session | Type | Objectif |
|---|---|---|
| R1 ↔ R2 | OSPF + iBGP | Échange interne dans AS100 |
| R1 ↔ ISP-A | eBGP | Transit principal |
| R2 ↔ ISP-B | eBGP | Transit secondaire |
