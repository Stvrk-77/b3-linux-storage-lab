# NFS — Stockage fichier

## Installation et export

```bash
sudo apt update
sudo apt install -y nfs-kernel-server nfs-common
sudo mkdir -p /srv/nfs/b3
sudo nano /etc/exports
```

Configuration :

```text
/srv/nfs/b3 127.0.0.1(rw,sync,no_subtree_check)
```

`rw` autorise l'écriture, `sync` impose les réponses synchrones aux écritures, `no_subtree_check` désactive la vérification du sous-arbre. `root_squash` est actif par défaut.

```bash
sudo exportfs -rav
sudo exportfs -v
sudo systemctl status nfs-kernel-server --no-pager
sudo /usr/sbin/showmount -e localhost
sudo mkdir -p /mnt/nfs-b3
sudo mount -t nfs localhost:/srv/nfs/b3 /mnt/nfs-b3
findmnt /mnt/nfs-b3
```

Résultats : export vers 127.0.0.1, service enabled et active (exited), montage NFS 4.2 en rw sur TCP. L'état exited est normal pour cette unité de démarrage.

![Export et montage](../captures/nfs-showmount-findmnt.png)

![Service NFS](../captures/nfs-service-status.png)

## Tests et permissions

```bash
cat /mnt/nfs-b3/readme.txt
diff /srv/nfs/b3/readme.txt /mnt/nfs-b3/readme.txt
sudo chown stark:stark /srv/nfs/b3
sudo chown stark:stark /srv/nfs/b3/client_test.txt
touch /mnt/nfs-b3/test_stark.txt
echo "Écrit depuis le client NFS - $(date)" | tee /mnt/nfs-b3/client_test.txt
cat /srv/nfs/b3/client_test.txt
sha256sum /srv/nfs/b3/data_random.bin /mnt/nfs-b3/data_random.bin
id
stat /mnt/nfs-b3/readme.txt
sudo cat /mnt/nfs-b3/root_file.txt
sudo stat /mnt/nfs-b3/root_file.txt
sudo cat /srv/nfs/b3/root_file.txt
```

Lecture : `Fichier de test NFS - B3 Informatique`. Diff sans sortie. Écriture réussie après correction des propriétaires et utilisation de stark sans sudo. Les deux SHA-256 du fichier de 5 Mio sont identiques : `63d986c69606ba4c9e8561f114eb19c190b5bfa612184bcd301a101565a6b70c`.

`id` : UID/GID 1000. `readme.txt` : root:root, 0644. `root_file.txt` : root:root, 0600 ; lecture via NFS refusée même avec sudo, lecture locale avec sudo réussie (fichier vide). Root squash transforme l'identité de la requête root, pas le propriétaire enregistré du fichier.

## Preuves TXT sur la VM

`nfs-ecriture.txt`, `nfs-exports.txt`, `nfs-findmnt.txt`, `nfs-integrite.txt`, `nfs-showmount.txt`, `nfs-status.txt`.
