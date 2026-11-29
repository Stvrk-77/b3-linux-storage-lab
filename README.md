# Linux Storage Lab

![Debian 13](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![NFS 4.2](https://img.shields.io/badge/NFS-4.2-2563EB)
![Samba](https://img.shields.io/badge/SMB-Samba-2563EB)
![iSCSI LIO](https://img.shields.io/badge/iSCSI-LIO-2563EB)

Laboratoire de stockage réseau réalisé en B3 Informatique à Ynov Bordeaux. Sous Debian 13 dans VirtualBox, j’ai déployé trois services, vérifié les accès depuis Linux et Windows, puis documenté les résultats et les incidents.

## Résultats

| Technologie | Type | Validations |
| --- | --- | --- |
| [NFS 4.2](docs/nfs.md) | Fichier | Export, montage en boucle locale, lecture et écriture, contrôle SHA-256 |
| [SMB / Samba](docs/samba.md) | Fichier | Authentification, permissions Unix, transfert et accès via le lecteur Windows Z: |
| [iSCSI / LIO](docs/iscsi.md) | Bloc | Découverte de la cible, session, exposition d’une LUN de 2 Gio et montage EXT4 |

## Architecture

```mermaid
flowchart TD
    Windows["Client Windows"]
    subgraph VM["VM Debian 13 · VirtualBox"]
        Linux["Client Linux"]
        NFS["Export NFS"]
        Samba["Partage Samba"]
        LIO["Cible LIO · LUN 2 Gio"]
        Linux -->|"NFS · boucle locale"| NFS
        Linux -->|"SMB · accès local"| Samba
        Linux -->|"iSCSI · boucle locale"| LIO
    end
    Windows -->|"SMB · réseau du lab"| Samba
```

La cible iSCSI expose une LUN adossée à un fichier. L’initiateur Linux voit cette LUN comme un disque, qu’il formate et monte en EXT4.

## Compétences mises en pratique

- Administration Linux avec systemd, les montages et les systèmes de fichiers.
- Gestion des accès avec les groupes Unix, SGID, `root_squash` et les ACL iSCSI.
- Diagnostic des services à partir des ports, des journaux, des sessions et des permissions.
- Validation par des tests de transfert, des contrôles SHA-256 et des preuves documentées.

## Documentation et preuves

- [Compte rendu du TP](docs/compte-rendu.md)
- [Comparatif du stockage fichier et bloc](docs/comparatif.md)
- [Journal des incidents et résolutions](docs/journal-incidents.md)
- [Sorties de commandes](preuves/)

Un essai d’écriture séquentielle iSCSI en boucle locale a donné **37,0 Mo/s** sur 100 Mio. La persistance après redémarrage et les performances comparées des trois protocoles restent à tester.
