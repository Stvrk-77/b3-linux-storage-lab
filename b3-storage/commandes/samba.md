# SMB / Samba — Stockage fichier

## Installation et configuration

```bash
sudo apt install -y samba smbclient
systemctl status smbd --no-pager
systemctl status nmbd --no-pager
sudo ss -lntup | grep -E '445|139|137|138'
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo mkdir -p /srv/samba/b3
sudo groupadd b3-students
sudo chown root:b3-students /srv/samba/b3
sudo chmod 2770 /srv/samba/b3
sudo useradd -m -s /bin/bash etudiant
sudo usermod -aG b3-students etudiant
sudo smbpasswd -a etudiant
sudo smbpasswd -e etudiant
sudo pdbedit -L
sudo nano /etc/samba/smb.conf
```

Partage ajouté :

```ini
[b3]
    comment = Partage B3 Informatique
    path = /srv/samba/b3
    browseable = yes
    read only = no
    valid users = @b3-students
    create mask = 0660
    directory mask = 0770
```

```bash
testparm
sudo systemctl restart smbd
systemctl status smbd --no-pager
sudo ss -lntup | grep smbd
```

Résultats : Samba 4.22.11, configuration chargée correctement, smbd et nmbd actifs. TCP 445/139 et UDP 137/138. SGID (2770) fait hériter le groupe aux nouveaux objets. L'identité Unix et le compte Samba sont nécessaires ; aucun mot de passe n'est reproduit.

![Services Samba](../captures/samba-services-status.png)

## Tests Linux

```bash
smbclient -L localhost -N
smbclient -L localhost -U etudiant
smbclient //localhost/b3 -U etudiant
```

Dans smbclient :

```text
ls
mkdir test_samba
cd test_samba
put /etc/hostname hostname_client.txt
get hostname_client.txt /tmp/recup.txt
quit
```

```bash
cat /etc/hostname
cat /tmp/recup.txt
diff /etc/hostname /tmp/recup.txt
sha256sum /etc/hostname /tmp/recup.txt
sudo ls -la /srv/samba/b3/test_samba/
sudo stat /srv/samba/b3/test_samba/hostname_client.txt
groups etudiant
id etudiant
testparm -s 2>/dev/null | grep -A 10 '^\[b3\]'
```

Résultats : partage visible avec et sans authentification (visibilité ≠ accès), SMB1 désactivé. Transfert de 5 octets, contenu `vbox`, diff vide, empreintes identiques. Fichier etudiant:b3-students, 0660 ; répertoire 2770. Le groupe b3-students est bien présent.

![Liste des partages](../captures/samba-list-partages.png)

## Client Windows (PowerShell)

```powershell
Test-NetConnection -ComputerName 192.10.10.33 -Port 445
net use
net use Z: \\192.10.10.33\b3 /user:WORKGROUP\etudiant *
"Fichier cree depuis Windows" | Set-Content Z:\test_windows.txt
explorer Z:\
```

TCP 445 accessible ; connexion réussie avec le compte explicite WORKGROUP. Vérification sur Debian :

```bash
sudo ls -la /srv/samba/b3/
sudo cat /srv/samba/b3/test_windows.txt
```

Résultat : fichier de 29 octets, etudiant:b3-students, 0660, texte attendu.

![Lecteur réseau Windows](../captures/samba-acces-windows.png)

## Preuves TXT sur la VM

`samba-diagnostic.txt`, `samba-integrite.txt`, `samba-list-anonyme.txt`, `samba-list-auth.txt`, `samba-nmbd.txt`, `samba-permissions.txt`, `samba-ports.txt`, `samba-smbd.txt`, `samba-testparm.txt`, `samba-windows.txt`.
