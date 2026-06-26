# TP3 — Interconnexion BGP multi-AS sur GNS3

![Architecture logique](assets/diagrams/architecture_logique_bgp.png)

## 1. Présentation

Ce projet présente la mise en place d’une architecture réseau **multi-AS** sous **GNS3** avec des routeurs Cisco.  
Le scénario simule une entreprise connectée à deux fournisseurs Internet avec du routage **BGP**, une redondance de lien, des politiques de préférence de chemin et une protection contre un hijack de préfixe.

L’objectif est de montrer une compréhension pratique de :

- l’adressage IP ;
- OSPF en interne ;
- eBGP entre systèmes autonomes ;
- iBGP dans un même AS ;
- LOCAL_PREF ;
- AS_PATH Prepending ;
- filtrage par prefix-list ;
- résilience BGP ;
- protection contre un hijack BGP.

---

## 2. Architecture du projet

La topologie est composée de trois systèmes autonomes :

| AS | Rôle | Équipements |
|---:|---|---|
| AS100 | Entreprise | R1, R2 |
| AS200 | Fournisseur principal | ISP-A |
| AS300 | Fournisseur secondaire | ISP-B |

![Architecture physique](assets/diagrams/architecture_physique_equipements.png)

---

## 3. Topologie GNS3

Capture de la topologie réalisée dans GNS3 :

![Topologie GNS3](assets/screenshots/topologie_gns3_capture.png)

> Le fichier exporté GNS3 doit être placé dans le dossier `gns3_project/`.  
> Pour un dépôt GitHub public, il est recommandé de **ne pas publier les images IOS Cisco**, car elles sont soumises à licence.

---

## 4. Plan d’adressage

| Lien | Réseau | Côté A | Côté B |
|---|---|---|---|
| R1 ↔ ISP-A | 10.0.12.0/30 | R1 : 10.0.12.1 | ISP-A : 10.0.12.2 |
| R1 ↔ R2 | 10.0.1.0/30 | R1 : 10.0.1.1 | R2 : 10.0.1.2 |
| R2 ↔ ISP-B | 10.0.23.0/30 | R2 : 10.0.23.1 | ISP-B : 10.0.23.2 |

### Loopbacks

| Routeur | Loopback0 | Loopback1 |
|---|---|---|
| R1 | 1.1.1.1/32 | 192.168.10.1/24 |
| R2 | 2.2.2.2/32 | 192.168.20.1/24 |
| ISP-A | 3.3.3.3/32 | 172.16.0.1/16 |
| ISP-B | 4.4.4.4/32 | 172.17.0.1/16 |

---

## 5. Fonctionnalités configurées

![Politiques BGP](assets/diagrams/politiques_bgp.png)

### OSPF

OSPF est utilisé entre R1 et R2 pour permettre la connectivité interne de l’AS100, notamment entre les loopbacks utilisées pour iBGP.

### eBGP

Deux sessions eBGP sont configurées :

- R1 ↔ ISP-A ;
- R2 ↔ ISP-B.

### iBGP

Une session iBGP est configurée entre R1 et R2 via les loopbacks :

- R1 : 1.1.1.1 ;
- R2 : 2.2.2.2.

La commande `next-hop-self` est utilisée pour garantir que les routes reçues par eBGP restent joignables dans l’AS100.

### LOCAL_PREF

Le trafic sortant de l’entreprise privilégie ISP-A grâce à une préférence locale supérieure :

```text
LOCAL_PREF ISP-A = 200
LOCAL_PREF ISP-B = 100
```

### AS_PATH Prepending

Le lien vers ISP-B est rendu moins attractif pour le trafic entrant :

```text
AS_PATH observé : 100 100 100 100
```

### Prefix-list

Les annonces sortantes sont limitées aux préfixes internes de l’entreprise :

```text
192.168.10.0/24
192.168.20.0/24
```

### Anti-hijack

Un hijack est simulé avec le préfixe :

```text
172.16.1.0/24
```

Il est ensuite bloqué avec une prefix-list entrante sur R2.

---

## 6. Résultats obtenus

| Test | Résultat |
|---|---|
| OSPF R1 ↔ R2 | FULL |
| eBGP R1 ↔ ISP-A | Established |
| eBGP R2 ↔ ISP-B | Established |
| iBGP R1 ↔ R2 | Established |
| LOCAL_PREF | ISP-A préféré |
| AS_PATH Prepending | Fonctionnel |
| Prefix-list sortante | Fonctionnelle |
| Anti-hijack | Préfixe frauduleux bloqué |

---

## 7. Organisation du dépôt

```text
Projet_BGP/
├── README.md
├── assets/
│   ├── diagrams/
│   │   ├── architecture_logique_bgp.png
│   │   ├── architecture_physique_equipements.png
│   │   └── politiques_bgp.png
│   └── screenshots/
│       └── topologie_gns3_capture.png
├── commands/
│   ├── commandes_configuration.md
│   ├── commandes_verification.md
│   └── commandes_github.md
├── configs/
│   ├── R1.txt
│   ├── R2.txt
│   ├── ISP-A.txt
│   └── ISP-B.txt
├── docs/
│   ├── 01_contexte_objectifs.md
│   ├── 02_architecture.md
│   ├── 03_plan_adressage.md
│   ├── 04_routage_ospf_bgp.md
│   ├── 05_policies_bgp.md
│   ├── 06_tests_validation.md
│   ├── 07_reponses_q1_q10.md
│   └── 08_synthese.md
├── gns3_project/
│   └── README.md
└── exports/
    └── README.md
```

---

## 8. Lancer le projet

1. Ouvrir GNS3.
2. Importer le projet portable depuis `gns3_project/`.
3. Démarrer les routeurs.
4. Vérifier les sessions :

```cisco
show ip ospf neighbor
show ip bgp summary
show ip bgp
show ip route bgp
```

---

## 9. Auteur

Projet réalisé par **Emmanuel Christian Mbok Batoum**.



## Présentation visuelle du projet

Le dépôt contient également une vue d'ensemble professionnelle du projet réalisée à partir de la topologie GNS3 réellement utilisée pendant le TP.

Fichier :

```text
assets/showcase/projet_bgp_showcase.png
```

Cette illustration regroupe :
- la topologie GNS3 ;
- l'architecture logique ;
- l'architecture physique équivalente ;
- les politiques BGP ;
- les captures de validation ;
- l'organisation du dépôt GitHub.
