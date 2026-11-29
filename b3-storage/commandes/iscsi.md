# iSCSI — Stockage bloc

## Installation et préparation

```bash
sudo apt install -y targetcli-fb
sudo apt install -y open-iscsi
sudo systemctl start targetclid
sudo systemctl start iscsid
systemctl status targetclid --no-pager
systemctl status iscsid --no-pager
sudo cat /etc/iscsi/initiatorname.iscsi
INITIATOR_IQN=$(sudo grep ^InitiatorName /etc/iscsi/initiatorname.iscsi | cut -d= -f2)
echo "Mon IQN : $INITIATOR_IQN"
sudo mkdir -p /srv/iscsi
sudo fallocate -l 2G /srv/iscsi/lun0.img
ls -lh /srv/iscsi/lun0.img
sudo du -h /srv/iscsi/lun0.img
df -h /
```

Résultats : targetcli-fb 2.1.53, open-iscsi 2.1.11 ; services actifs. Image 2 Gio ; initiateur `iqn.1993-08.org.debian:01:43119baf87a8`.

## Configuration du target

```bash
sudo targetcli
```

Dans targetcli :

```text
/backstores/fileio create lun0 /srv/iscsi/lun0.img 2G
/iscsi create iqn.2026-11.com.b3lab:target01
/iscsi/iqn.2026-11.com.b3lab:target01/tpg1/luns create /backstores/fileio/lun0
/iscsi/iqn.2026-11.com.b3lab:target01/tpg1/acls create iqn.1993-08.org.debian:01:43119baf87a8
/iscsi/iqn.2026-11.com.b3lab:target01/tpg1/portals delete 0.0.0.0 3260
/iscsi/iqn.2026-11.com.b3lab:target01/tpg1/portals create 127.0.0.1 3260
ls
saveconfig
exit
```

```bash
sudo targetcli ls
sudo ls -lh /etc/rtslib-fb-target/saveconfig.json
sudo ss -lntp | grep 3260
```

Résultats : LUN 0 mappée en rw, ACL unique, portail loopback 3260/TCP, configuration sauvegardée. Restriction à localhost ajoutée pour ce laboratoire sans CHAP ; l'IQN n'est pas un secret d'authentification. Restauration automatique au démarrage non vérifiée.

![Configuration target](../captures/iscsi-target-config.png)

## Découverte et connexion

```bash
sudo iscsiadm --mode discovery --type sendtargets --portal 127.0.0.1
sudo iscsiadm --mode node --op show | more
lsblk
sudo iscsiadm --mode node --targetname iqn.2026-11.com.b3lab:target01 --portal 127.0.0.1:3260 --login
sudo iscsiadm --mode session
lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,TRAN,MOUNTPOINTS
sudo dmesg | grep -Ei 'iscsi|sdb' | tail -30
sudo iscsiadm --mode session -P 3
```

Résultats : découverte du target, login réussi, session 1, LOGGED_IN, LUN 0 attachée à sdb, modèle lun0, transport iscsi. 4 194 304 blocs de 512 octets = 2 Gio.

## Formatage et montage

Attention : les commandes suivantes ont été exécutées uniquement après identification de la LUN vide. Ne jamais formater le disque système sda. Le nom sdb peut changer.

```bash
sudo wipefs -n /dev/sdb
sudo mkfs.ext4 /dev/sdb
lsblk -f
sudo mkdir -p /mnt/iscsi-lun
sudo mount /dev/sdb /mnt/iscsi-lun
findmnt /mnt/iscsi-lun
df -h /mnt/iscsi-lun
ls -la /mnt/iscsi-lun
```

Aucune signature détectée avant formatage. EXT4 créé : 524 288 blocs de 4 Kio, 131 072 inodes, journal 64 Mio, UUID `a8d3f2c5-3986-406c-b1d4-f7208ccd7335`. Montage rw réussi ; lost+found présent. 536 Kio utilisés, 1,8 Gio disponibles initialement.

![Session et disque](../captures/iscsi-session.png)

## Validation

```bash
echo "Stockage bloc iSCSI - B3 - $(date)" | sudo tee /mnt/iscsi-lun/test_iscsi.txt
cat /mnt/iscsi-lun/test_iscsi.txt
sudo dd if=/dev/zero of=/mnt/iscsi-lun/test_perf.bin bs=1M count=100 conv=fdatasync
df -h /mnt/iscsi-lun
ls -lh /mnt/iscsi-lun
```

Lecture et écriture réussies. `dd` : 100+0 records in/out, 104857600 octets, 2.83285 s, 37.0 MB/s. Après test : 101 Mio utilisés, 1,7 Gio disponibles, 6 %. Mesure unique en boucle locale avec synchronisation finale, pas un benchmark de SAN distant.

![Validation](../captures/iscsi-validation.png)

![Mesure initiale conservée dans un fichier texte](../captures/iscsi-performance.png)

## Preuves TXT sur la VM

`iscsi-backstore.txt`, `iscsi-discovery.txt`, `iscsi-dmesg.txt`, `iscsi-iscsid.txt`, `iscsi-lsblk.txt`, `iscsi-montage.txt`, `iscsi-performance.txt`, `iscsi-port.txt`, `iscsi-session-detail.txt`, `iscsi-session.txt`, `iscsi-targetclid.txt`, `iscsi-target-config.txt`, `iscsi-validation.txt`.
