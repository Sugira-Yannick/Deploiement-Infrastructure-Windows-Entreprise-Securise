![Infrastructure Windows d'entreprise sécurisée](https://repository-images.githubusercontent.com/1149751215/d7a356a5-e7df-4a7a-92c1-8ef1c59c7255)

# Infrastructure Windows d'entreprise sécurisée

Conception et déploiement d'un domaine Windows sur deux sites (Site A et Site B) : routage, VLSM, Active Directory répliqué, DHCP en failover, fichiers AGDLP, IPAM, puis audit de l'annuaire et déploiement de Windows LAPS.

**Dossier en ligne :** https://sugira-yannick.github.io/Deploiement-Infrastructure-Windows-Entreprise-Securise/

**Anatomy interactive :** https://sugira-yannick.github.io/Deploiement-Infrastructure-Windows-Entreprise-Securise/Windows_Server_Anatomy.html
31 briques en 8 zones, 8 trajets simulés et 11 flux commentés, de la passerelle à l'audit de l'annuaire.

## Topologie

![Topologie](Images/Typologie-Globale.PNG)

Bloc `172.16.0.0/21` découpé en VLSM pour 547 adresses nécessaires, avec quatre /24 libres pour la suite.

| Segment | Réseau | VLAN | Passerelle |
|---|---|---|---|
| Utilisateurs Site A | 172.16.0.0/24 | 10 | 172.16.0.254 |
| Utilisateurs Site B | 172.16.1.0/24 | 20 | 172.16.1.254 |
| Serveurs Site A | 172.16.2.0/26 | 30 | 172.16.2.62 |
| Serveurs Site B | 172.16.2.64/26 | 40 | 172.16.2.126 |
| Interconnexion | 172.16.2.128/28 | 50 | 172.16.2.142 |
| Management | 172.16.4.0/24 | 99 | 172.16.4.1 |

## Déploiement

| Étape | Machines | Contenu |
|---|---|---|
| Routage | RT01, RT02, RT03 | RRAS en PowerShell, routes statiques, NAT de sortie, relais DHCP |
| Commutation | SW-Access | trunks 802.1Q, SSH uniquement, bannière |
| Annuaire | SRV-01 (Site A), SRV-03 (Site B) | forêt `afci.lab`, deux DC répliqués |
| DHCP | SRV-01 + SRV-03 | une étendue par site, failover entre les deux |
| Fichiers | SRV-02 | partages Commun / Formation / Administration, NTFS en AGDLP |
| IPAM | SRV-02 | inventaire des plages et des baux |
| Administration | PC-Admin | administration centralisée par Windows Admin Center |
| Comptes locaux | OU Ordinateurs | Windows LAPS, un mot de passe propre à chaque machine, déployé après l'audit du 16/01/2026 |

Toutes les commandes sont dans la version technique du dossier, rejouables de A à Z.

## Audit

| Outil | Résultat |
|---|---|
| Purple Knight | 87 % (C+) |
| PingCastle | risque 65/100 (plus bas = mieux), rapport complet dans [`Audit/`](Audit/) |

| | |
|---|---|
| ![Purple Knight](Images/Purple-Knight-Score.PNG) | ![PingCastle](Images/Pingcastle-Score.PNG) |

## Tests utilisateurs

| | |
|---|---|
| ![Accès autorisé](Images/Utilisateur-PC-Direction-Partage-Acces.PNG) | ![Accès refusé](Images/Utilisateur-PC-Direction-Partage-Refuse.PNG) |
| Direction : accès à son partage | Direction : refus sur un partage hors périmètre |

## Contenu du dépôt

```text
index.html                    dossier technique + rapport de validation
Windows_Server_Anatomy.html   Anatomy interactive de l'infrastructure
Audit/                        rapports PingCastle et Purple Knight
Images/                       captures de chaque étape
```

## Licence

Documentation sous licence [CC BY-NC-SA 4.0](LICENSE).
