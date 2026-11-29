# Journal des incidents

| Incident observé | Hypothèses et vérifications | Solution / résultat |
|---|---|---|
| NFS : Permission denied à l'écriture | Répertoire root:root 0755 ; root_squash actif ; fichier existant root:root 0644 | Chown du répertoire et du fichier vers utilisateur-lab ; écriture sans sudo réussie |
| NFS : lecture root_file.txt refusée via NFS | stat : root:root 0600 ; exportfs -v : root_squash | Comportement de sécurité attendu ; sudo cat local réussi, pas de désactivation de root_squash |
| NFS : montage absent | findmnt vide ; serveur actif et export présent ; redémarrage possible mais non établi | Remontage manuel réussi ; pas de fstab configuré |
| showmount introuvable | Commande absente du PATH utilisateur | Utilisation de sudo /usr/sbin/showmount -e localhost |
| Samba : accès Windows refusé | TCP 445 accessible ; smbclient local fonctionne ; net use initialement vide ; chemin GUI mal saisi puis refus d'identification | net use Z: avec WORKGROUP\\etudiant et saisie du mot de passe ; succès. Cause exacte non isolée |
| iSCSI : premier test dd interrompu | Commande collée deux fois ; Ctrl+C ; fichier absent | Relance sur une seule ligne ; 100 Mio écrits, 37 Mo/s |
| Commandes PowerShell saisies dans Bash | Get-ChildItem : command not found | Exécution depuis Windows ; lecteur Z: confirmé |

## Avertissements et diagnostics

- NFS : `lockd configuration failure` visible dans la capture finale ; service démarré avec code 0, montage NFS 4.2 réussi. Cause non investiguée.
- Samba : avertissement GnuTLS sur compatibilité cryptographique ; configuration chargée. Journaux partiellement inaccessibles sans privilèges ; services actifs.
- Diagnostic préventif Samba : groupes, id et testparm vérifiés ; aucun incident d'écriture authentifiée provoqué.
- Le montage NFS et la session iSCSI sont manuels ; persistance au redémarrage non démontrée. SMB Direct n'a pas été activé, car le partage Windows fonctionnait déjà.
