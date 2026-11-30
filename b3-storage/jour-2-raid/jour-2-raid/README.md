# TP Stockage — Jour 2 : RAID1 logiciel sous Linux

**Formation :** B3 Informatique — Infrastructure systèmes et réseaux  
**Date :** 30 novembre 2026  
**Environnement :** Debian sous VirtualBox  
**Périmètre :** partie RAID du support « Fondamentaux du Stockage — jour 2 », pages 1 à 21.

## 1. Objectifs

- Construire un RAID1 logiciel avec `mdadm` et des disques virtuels loop.
- Configurer un disque de secours (Hot Spare).
- Simuler une panne, observer la reconstruction et remplacer le membre défaillant.
- Vérifier l'intégrité des données par SHA256.

## 2. Architecture

```mermaid
flowchart TD
    A[Applications] --> B[/mnt/raid1]
    B --> C[ext4 - raid1data]
    C --> D[RAID1 - /dev/md0]
    D --> E[loop0 - actif]
    D --> F[loop1 - actif initial]
    D -.-> G[loop2 - spare initial]
    E --> H[disk1.img]
    F --> I[disk2.img]
    G --> J[disk3.img]
    K[loop3 - remplacement] --> L[disk4.img]
```

Les quatre fichiers ont une capacité logique de 1 Gio chacun. Le miroir possède deux membres actifs et un spare. Les manipulations portent exclusivement sur les périphériques virtuels du laboratoire, pas sur le disque système.

## 3. Préparation et création des disques (étapes 1 à 5)

```bash
sudo apt update && sudo apt install -y mdadm fio sysstat iotop
mkdir -p ~/b3storage/disks && cd ~/b3storage/disks
for i in 1 2 3 4; do truncate -s 1G disk$i.img; done
ls -lhs
du -h disk*.img
```

`truncate` crée des fichiers creux (sparse). Initialement, `du` a affiché 0 pour les quatre fichiers : les blocs sont alloués lors des écritures. La capture suivante a été réalisée après la panne et montre donc leur occupation réelle ultérieure, non leur état initial.

![Occupation des fichiers après reconstruction](captures/01_disques_sparse.png)

Le disque 3 occupe 1023 Mio après reconstruction, contre 233 Mio pour les disques 1 et 2. Le disque 4 n'avait encore aucun bloc alloué au moment de la capture. Cette différence est cohérente avec la copie des blocs lors de la reconstruction.

```bash
for i in 1 2 3 4; do sudo losetup -fP --show disk$i.img; done
sudo losetup -a
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
```

| Fichier | Périphérique | Rôle initial |
|---|---|---|
| disk1.img | /dev/loop0 | Actif |
| disk2.img | /dev/loop1 | Actif |
| disk3.img | /dev/loop2 | Spare |
| disk4.img | /dev/loop3 | Remplacement disponible |

![Associations loop](captures/02_association_loop.png)

La vérification initiale a identifié quatre loops de 1 Gio et le disque système `sda` de 20 Gio. La capture ci-dessous, réalisée ultérieurement, montre également le volume RAID monté.

![Périphériques blocs](captures/03_verification_disques.png)

## 4. Création et inspection du RAID (étapes 6 à 8)

```bash
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 \
/dev/loop0 /dev/loop1 --spare-devices=1 /dev/loop2
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

La création a été confirmée par la sortie suivante, conservée dans le journal textuel du TP :

```text
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md0 started.
```

Le bitmap interne a été activé pour suivre les zones modifiées. L'état initial observé était :

```text
md0 : active raid1 loop2[2](S) loop1[1] loop0[0]
      1046528 blocks super 1.2 [2/2] [UU]
```

| Indicateur initial | Valeur observée |
|---|---|
| State | clean |
| Array Size | 1022 Mio |
| Active Devices | 2 |
| Working Devices | 3 |
| Failed Devices | 0 |
| Spare Devices | 1 |

Les preuves initiales sont textuelles : aucune capture ultérieure n'est présentée comme une preuve de l'état initial. Une tentative de recréation a retourné `Device or resource busy` ; elle n'est pas retenue comme preuve de réussite.

## 5. Formatage et montage (étapes 9 et 10)

```bash
sudo mkfs.ext4 -L raid1data /dev/md0
sudo blkid /dev/md0
sudo mkdir -p /mnt/raid1 && sudo mount /dev/md0 /mnt/raid1
df -h /mnt/raid1
findmnt /mnt/raid1
```

Le système de fichiers est créé sur le volume RAID, jamais sur ses membres individuels.

![Système de fichiers ext4](captures/07_formatage_ext4.png)

Le premier montage a affiché 988 Mio de capacité, 276 Kio utilisés et 921 Mio disponibles. Après création du fichier témoin, la capture montre 201 Mio utilisés, 721 Mio disponibles et 22 % d'occupation.

![Montage du RAID](captures/08_montage_raid.png)

Deux disques actifs de 1 Gio fournissent environ 1 Gio utile en RAID1, car les données sont dupliquées. Les métadonnées et les réservations ext4 expliquent les écarts de capacité.

## 6. Données témoins (étape 11)

```bash
sudo dd if=/dev/urandom of=/mnt/raid1/test.bin bs=1M count=200
sha256sum /mnt/raid1/test.bin > ~/b3storage/ref.sha256
ls -lh /mnt/raid1/test.bin
cat ~/b3storage/ref.sha256
```

Le fichier de 200 Mio est confirmé par la capture. L'empreinte est conservée hors du RAID pour servir de référence indépendante.

```text
d3f607d0ef2e681f9b5e48b7607b33faca7de7b40f8cf4cc80289257e4892f67  /mnt/raid1/test.bin
```

![Fichier témoin et empreinte](captures/09_empreinte_sha256.png)

## 7. Simulation de panne et reconstruction (étapes 12 et 13)

```bash
sudo mdadm /dev/md0 --fail /dev/loop1
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

La commande de simulation n'a pas affiché de message, mais son succès est confirmé par `loop1(F)`. Lors de la consultation, le spare `loop2` avait déjà pris le relais et le miroir était revenu à `[2/2] [UU]`.

![Panne et reconstruction automatique](captures/10_simulation_panne.png)

| Indicateur | Avant | Après reconstruction |
|---|---|---|
| Membres actifs | loop0, loop1 | loop0, loop2 |
| Failed Devices | 0 | 1 |
| Spare Devices | 1 | 0 |
| État | clean | clean |

L'état dégradé transitoire `[2/1] [U_]` est attendu théoriquement, mais n'a pas été capturé. La vitesse et la durée de reconstruction n'ont pas été mesurées.

## 8. Retrait du membre défaillant (étape 14)

```bash
sudo mdadm /dev/md0 --remove /dev/loop1
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

```text
mdadm: hot removed /dev/loop1 from /dev/md0
```

Le membre défaillant disparaît de la grappe. Les deux membres actifs restent synchronisés, sans spare à ce stade.

![Retrait du membre défaillant](captures/11_retrait_disque_defaillant.png)

## 9. Ajout du remplacement (étape 15)

```bash
sudo mdadm /dev/md0 --add /dev/loop3
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

La grappe étant déjà complète, `loop3` devient le nouveau spare, et non un troisième membre actif.

![Ajout du nouveau spare](captures/12_ajout_disque_remplacement.png)

## 10. État final de reconstruction (étape 16)

```bash
watch -n1 cat /proc/mdstat
sudo mdadm --detail /dev/md0 | grep -E 'State|Rebuild'
```

La vérification finale confirme `State : clean`, sans reconstruction en cours. La capture ne permet pas de mesurer la durée ou le débit de reconstruction.

![Reconstruction terminée](captures/13_reconstruction_terminee.png)

```mermaid
flowchart TD
    A[ext4 - /mnt/raid1] --> B[md0 - RAID1 clean]
    B --> C[loop0 - actif]
    B --> D[loop2 - actif]
    B -.-> E[loop3 - nouveau spare]
    F[loop1 - retiré]
```

## 11. Vérification finale d'intégrité

```bash
ls -lh /mnt/raid1/test.bin
cat ~/b3storage/ref.sha256
sha256sum -c ~/b3storage/ref.sha256
```

Résultat observé :

```text
/mnt/raid1/test.bin: OK
```

![Vérification SHA256 réussie](captures/14_verification_integrite_sha256.png)

L'empreinte correspond à la référence : l'intégrité du fichier témoin après la panne et la reconstruction est confirmée.

## 12. Questions de synthèse

**Les données sont-elles restées accessibles pendant la panne ?** Le RAID1 est conçu pour maintenir l'accès avec un membre actif valide. La lecture pendant l'état dégradé n'a toutefois pas été directement testée dans ce TP. La lecture et l'intégrité après reconstruction sont confirmées.

**Que se passe-t-il si le dernier membre actif tombe en panne pendant la reconstruction ?** Le volume peut devenir indisponible et les données peuvent être perdues.

**Pourquoi le RAID ne remplace-t-il pas une sauvegarde ?** Le miroir réplique les écritures, y compris les suppressions accidentelles et les corruptions logiques. Une sauvegarde indépendante permet de restaurer un état antérieur.

## 13. Validation et conclusion

| Critère du support | Preuve | Résultat technique |
|---|---|---|
| md0 actif en [UU] | Captures 12 et 13 | Conforme |
| Panne tracée sur loop1 | Capture 10 | Conforme |
| Remplacement par loop3 | Capture 12 | Conforme : nouveau spare |
| Empreinte SHA256 OK | Capture 14 | Conforme |

Ce TP démontre la mise en œuvre d'un RAID1 logiciel, la reconstruction automatique via un Hot Spare, le retrait à chaud d'un membre défaillant et la restauration de la réserve de secours. Le fichier témoin a conservé son intégrité. La validation pédagogique par le professeur reste à obtenir. Les benchmarks fio et la supervision ne font pas partie des manipulations réalisées dans ce compte rendu.
