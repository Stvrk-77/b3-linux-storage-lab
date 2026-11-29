# Compte rendu — Stockage et sauvegarde, jour 1

**B3 Informatique — Infrastructure systèmes et réseaux**  
**Laboratoire :** Debian 13 (VirtualBox), hôte `debian-lab`, utilisateur `utilisateur-lab`  
**Dates des manipulations :** novembre 2026

## Objectif et périmètre

Mettre en œuvre et valider trois technologies de stockage : NFS, SMB/Samba et iSCSI. Le rendu couvre les travaux pratiques jusqu'à la synthèse de la page 99 du support *Stockage-et-Sauvegarde-Jour-1.pdf* (Ynov Bordeaux Campus). La suite théorique et le jour 2 sont exclus.

## Architecture

- Serveur et client Linux sur la même VM ; NFS et iSCSI utilisent la boucle locale.
- Samba : client Linux local et client Windows via le réseau de laboratoire (Debian 192.0.2.33, Windows 192.0.2.1).
- Disque système `/dev/sda` de 20 Gio ; LUN iSCSI de 2 Gio adossée à `/srv/iscsi/lun0.img`.
- Les adresses du réseau de laboratoire ont été remplacées par des adresses d’exemple.

## Résultats

| Technologie | Validation | Résultat |
|---|---|---|
| NFS | Export, montage, lecture, écriture, SHA-256 | Réussi ; NFS 4.2 |
| SMB | Authentification, transfert, permissions, accès Windows | Réussi ; lecteur Z: |
| iSCSI | Découverte, session, EXT4, montage, lecture/écriture | Réussi ; 2 Gio, 37 Mo/s en écriture séquentielle |

## Documentation

- [NFS : commandes et résultats](nfs.md)
- [Samba : commandes et résultats](samba.md)
- [iSCSI : commandes et résultats](iscsi.md)
- [Journal des incidents](journal-incidents.md)
- [Tableau comparatif](comparatif.md)

## Conclusion

Les trois solutions sont opérationnelles dans les conditions du laboratoire. NFS et SMB partagent des fichiers ; iSCSI expose des blocs et laisse l'initiateur gérer le système de fichiers. Le débit iSCSI mesuré ne constitue pas un benchmark comparatif : aucune mesure équivalente NFS/SMB, latence ou IOPS n'a été réalisée. La persistance des montages et de la session iSCSI après redémarrage n'a pas été validée.

## Pièces justificatives

Les [sorties de commandes anonymisées](../preuves/) documentent les validations du laboratoire. Les fiches de commandes présentent les résultats abrégés observés pendant le TP.
