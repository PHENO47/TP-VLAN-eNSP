# TP VLAN avec Huawei eNSP

## Présentation

Ce projet présente la conception et la configuration d'une architecture réseau segmentée en VLAN à l'aide du simulateur Huawei eNSP.

Il met en œuvre la segmentation du réseau, le routage inter-VLAN selon la méthode **Router-on-a-Stick** et l'attribution automatique des adresses IP par **DHCP**.

## Objectifs

- Créer et configurer les VLAN 10, 20, 30 et 40.
- Configurer les ports Access et Trunk.
- Mettre en place le routage inter-VLAN.
- Configurer les pools DHCP.
- Configurer les serveurs avec des adresses IP statiques.
- Vérifier la connectivité entre les différents équipements.

## Architecture réseau

Le laboratoire comprend :

- 1 routeur Huawei AR2220 (AR1).
- 1 commutateur Huawei S5700 (SW1).
- 4 PC clients.
- 2 serveurs.

### Schéma du réseau

![Topologie du réseau](docs/captures/schema-reseau.png)

## Plan d'adressage IP

| VLAN | Désignation | Réseau | Passerelle |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.254 |
| 20 | USERS | 192.168.20.0/24 | 192.168.20.254 |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.254 |
| 40 | DMZ | 192.168.40.0/24 | 192.168.40.254 |

Les VLAN 10 et 20 utilisent DHCP. Les serveurs des VLAN 30 et 40 utilisent des adresses IP statiques.

## Technologies utilisées

- Huawei eNSP
- Huawei VRP
- VLAN et IEEE 802.1Q
- Router-on-a-Stick
- DHCP
- IPv4

## Résultats des tests

Les tests réalisés ont confirmé :

- La communication entre les PC d'un même VLAN.
- La communication entre les différents VLAN.
- L'accès aux serveurs depuis les autres VLAN.
- La communication entre les deux serveurs.

Les preuves sont disponibles dans `docs/captures/`.

## Organisation du projet

```text
TP1-VLAN-SEGMENTATION/
├── src/
│   ├── topologie.topo
│   └── configs/
│       ├── AR1.cfg
│       └── SW1.cfg
├── docs/
│   ├── rapport.md
│   └── captures/
│       ├── schema-reseau.png
│       ├── dhcp-vlan10.png
│       ├── dhcp-vlan20.png
│       ├── vlan.png
│       └── connectivity.png
└── README.md
```

## Fichiers de configuration

Les configurations publiques nettoyées sont disponibles dans `src/configs/` :

- `AR1.cfg` : configuration du routeur.
- `SW1.cfg` : configuration du commutateur.

La topologie eNSP est disponible dans `src/topologie.topo`.

**Remarque :** les identifiants d'administration ont été retirés des configurations publiées. Les fichiers de travail originaux sont conservés séparément.

## Documentation

Le rapport détaillé du TP est disponible dans :

`docs/rapport.md`

Les captures d'écran des configurations et des tests sont disponibles dans :

`docs/captures/`

## Auteur

**PHENO47**

Projet pratique de réseaux informatiques — VLAN et routage inter-VLAN.
