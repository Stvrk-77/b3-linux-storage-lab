# Compte rendu — Stockage et sauvegarde, jour 1

**B3 Informatique — Infrastructure systèmes et réseaux**  
**Laboratoire :** Debian 13 (VirtualBox), hôte `vbox`, utilisateur `stark`  
**Dates des manipulations :** novembre 2026

## Objectif et périmètre

Mettre en œuvre et valider trois technologies de stockage : NFS, SMB/Samba et iSCSI. Le rendu couvre les travaux pratiques jusqu'à la synthèse de la page 99 du support *Stockage-et-Sauvegarde-Jour-1.pdf* (Ynov Bordeaux Campus). La suite théorique et le jour 2 sont exclus.

## Architecture

- Serveur et client Linux sur la même VM ; NFS et iSCSI utilisent la boucle locale.
- Samba : client Linux local et client Windows via le réseau de laboratoire (Debian 192.10.10.33, Windows 192.10.10.1).
- Disque système `/dev/sda` de 20 Gio ; LUN iSCSI de 2 Gio adossée à `/srv/iscsi/lun0.img`.
- Le réseau 192.10.10.0/24 utilisé dans ce laboratoire n'est pas une plage privée RFC 1918 ; en production, choisir un adressage adapté.

## Résultats

| Technologie | Validation | Résultat |
|---|---|---|
| NFS | Export, montage, lecture, écriture, SHA-256 | Réussi ; NFS 4.2 |
| SMB | Authentification, transfert, permissions, accès Windows | Réussi ; lecteur Z: |
| iSCSI | Découverte, session, EXT4, montage, lecture/écriture | Réussi ; 2 Gio, 37 Mo/s en écriture séquentielle |

## Documentation

- [NFS : commandes et résultats](commandes/nfs.md)
- [Samba : commandes et résultats](commandes/samba.md)
- [iSCSI : commandes et résultats](commandes/iscsi.md)
- [Journal des incidents](incidents/journal-incidents.md)
- [Tableau comparatif](comparatif-nfs-smb-iscsi.md)

## Conclusion

Les trois solutions sont opérationnelles dans les conditions du laboratoire. NFS et SMB partagent des fichiers ; iSCSI expose des blocs et laisse l'initiateur gérer le système de fichiers. Le débit iSCSI mesuré ne constitue pas un benchmark comparatif : aucune mesure équivalente NFS/SMB, latence ou IOPS n'a été réalisée. La persistance des montages et de la session iSCSI après redémarrage n'a pas été validée.

## Pièces justificatives

Les neuf captures PNG et les 29 fichiers TXT originaux transmis depuis la VM sont inclus dans `captures/`. Les fiches de commandes présentent les résultats abrégés observés pendant le TP.
