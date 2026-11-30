# Comparatif NFS / SMB / iSCSI

Tableau complété à partir des observations du TP et des critères des pages 84 et 99.

| Critère | NFS | SMB/Samba | iSCSI |
|---|---|---|---|
| Type | Fichier | Fichier | Bloc |
| Paquet serveur | nfs-kernel-server | samba | targetcli-fb |
| Paquet client | nfs-common | smbclient / cifs-utils | open-iscsi |
| Port principal TCP | 2049 | 445 | 3260 |
| Configuration | /etc/exports | /etc/samba/smb.conf | /etc/rtslib-fb-target/saveconfig.json |
| Vérification configuration | exportfs -rav (applique les exports) | testparm | targetcli ls |
| Liste / session | showmount -e localhost | smbclient -L localhost | iscsiadm --mode session |
| Gestion utilisateurs | UID/GID Unix, root_squash | Comptes Unix et Samba, groupe | ACL par IQN ; CHAP non configuré |
| Filesystem géré par | Serveur | Serveur | Initiateur |
| Problème rencontré | Permissions, montage absent | Accès Windows refusé | Commande dd mal collée |
| Solution | chown, écriture sans sudo, remontage | net use avec compte explicite | Relance correcte |
| Validation | NFS 4.2, intégrité OK | Transfert et accès Windows OK | EXT4, lecture/écriture OK |
| Débit mesuré | Non mesuré | Non mesuré | 37 Mo/s, écriture séquentielle |

**À retenir :** iSCSI présente un disque au client, qui crée son système de fichiers ; NFS et SMB présentent des fichiers déjà organisés côté serveur. Un EXT4 ordinaire ne doit pas être monté simultanément en écriture par plusieurs initiateurs indépendants.
