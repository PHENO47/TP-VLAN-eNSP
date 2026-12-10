# RAPPORT DE TP : CONFIGURATION D'UN RÉSEAU VLAN AVEC eNSP

## 1. Présentation du TP

Ce TP consiste à concevoir et à configurer un réseau informatique segmenté à l'aide de VLAN sur le simulateur Huawei eNSP.

L'objectif est de mettre en place plusieurs réseaux logiques indépendants, de configurer le routage inter-VLAN et d'assurer l'attribution automatique des adresses IP aux postes clients grâce au service DHCP.

## 2. Objectifs

Les principaux objectifs sont :

- Créer et configurer les VLAN 10, 20, 30 et 40.
- Affecter les ports du commutateur aux VLAN correspondants.
- Configurer une liaison trunk entre le commutateur SW1 et le routeur AR1.
- Mettre en place le routage inter-VLAN avec des sous-interfaces.
- Configurer les pools DHCP pour les VLAN 10 et 20.
- Configurer les serveurs avec des adresses IP statiques.
- Vérifier la communication entre les différents équipements.

## 3. Architecture du réseau

Le réseau est composé de :

- Un routeur Huawei AR1.
- Un commutateur Huawei S5700 SW1.
- Quatre ordinateurs clients.
- Deux serveurs.

Le routeur AR1 est relié au commutateur SW1 par une liaison trunk. Le routage inter-VLAN est assuré par les sous-interfaces du routeur.

Voir la capture : `captures/schema-reseau.png`.

## 4. Plan d'adressage IP

| VLAN | Nom | Réseau | Passerelle |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.254 |
| 20 | USERS | 192.168.20.0/24 | 192.168.20.254 |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.254 |
| 40 | DMZ | 192.168.40.0/24 | 192.168.40.254 |

### Adresses des équipements

| Équipement | Adresse IP | Attribution |
|---|---|---|
| PC1 | 192.168.10.200 | DHCP |
| PC2 | 192.168.10.199 | DHCP |
| PC3 | 192.168.20.200 | DHCP |
| PC4 | 192.168.20.199 | DHCP |
| Server1 | 192.168.30.10 | Statique |
| Server2 | 192.168.40.10 | Statique |

## 5. Configuration du commutateur SW1

Les VLAN suivants ont été créés :

- VLAN 10 : ADMIN.
- VLAN 20 : USERS.
- VLAN 30 : SERVERS.
- VLAN 40 : DMZ.

Les ports ont été affectés comme suit :

| Interface SW1 | Type | VLAN |
|---|---|---|
| GE0/0/1 | Trunk | 10, 20, 30, 40 |
| GE0/0/2 | Access | 10 |
| GE0/0/3 | Access | 10 |
| GE0/0/4 | Access | 20 |
| GE0/0/5 | Access | 20 |
| GE0/0/6 | Access | 30 |
| GE0/0/7 | Access | 40 |

La liaison GE0/0/1 transporte les VLAN vers le routeur AR1.

Voir la capture : `captures/vlan.png`.

## 6. Configuration du routeur AR1

Le routage inter-VLAN a été réalisé grâce à la méthode Router-on-a-Stick.

Les sous-interfaces configurées sont :

| Sous-interface | VLAN | Adresse IP |
|---|---|---|
| GE0/0/0.10 | 10 | 192.168.10.254/24 |
| GE0/0/0.20 | 20 | 192.168.20.254/24 |
| GE0/0/0.30 | 30 | 192.168.30.254/24 |
| GE0/0/0.40 | 40 | 192.168.40.254/24 |

Chaque sous-interface possède une adresse IP qui sert de passerelle aux équipements de son VLAN.

## 7. Configuration du service DHCP

Le service DHCP a été activé sur le routeur AR1.

Deux pools DHCP ont été configurés :

- `vlan10` pour le réseau 192.168.10.0/24.
- `vlan20` pour le réseau 192.168.20.0/24.

Les plages d'adresses utilisables pour les clients sont comprises entre 192.168.X.100 et 192.168.X.200.

Les paramètres distribués comprennent :

- L'adresse IP du client.
- Le masque de sous-réseau 255.255.255.0.
- La passerelle par défaut.
- Le serveur DNS 8.8.8.8.

Les quatre ordinateurs ont obtenu automatiquement leurs adresses IP.

Voir les captures :

- `captures/dhcp-vlan10.png`
- `captures/dhcp-vlan20.png`

## 8. Configuration des serveurs

Les deux serveurs ont été configurés manuellement avec des adresses IP statiques.

**Server1 :**
- Adresse IP : 192.168.30.10
- Masque : 255.255.255.0
- Passerelle : 192.168.30.254
- DNS : 8.8.8.8

**Server2 :**
- Adresse IP : 192.168.40.10
- Masque : 255.255.255.0
- Passerelle : 192.168.40.254
- DNS : 8.8.8.8

## 9. Tests de connectivité

Plusieurs tests ont été effectués afin de vérifier le fonctionnement du réseau.

| Test | Résultat |
|---|---|
| PC1 vers PC2 | Réussi |
| PC3 vers PC4 | Réussi |
| PC1 vers PC3 | Réussi |
| PC1 vers Server1 | Réussi |
| PC1 vers Server2 | Réussi |
| PC3 vers Server1 | Réussi |
| PC3 vers Server2 | Réussi |
| Server1 vers Server2 | Réussi |

Les tests ont confirmé la communication entre les postes d'un même VLAN, entre différents VLAN et avec les serveurs.

Voir la capture : `captures/connectivity.png`.

## 10. Conclusion

Ce TP a permis de mettre en pratique la segmentation d'un réseau informatique avec les VLAN sur Huawei eNSP.

La configuration du commutateur SW1, du routeur AR1, du routage inter-VLAN et du service DHCP a permis d'obtenir un réseau fonctionnel.

Les différents tests de connectivité ont confirmé le bon fonctionnement des communications entre les équipements des différents réseaux.

Ce travail constitue une mise en pratique des notions fondamentales de commutation, de routage et d'adressage IP.