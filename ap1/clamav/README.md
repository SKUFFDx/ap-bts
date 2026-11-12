# Installation et validation de ClamAV sur Debian 13

**BTS SIO · VM Proxmox 302 (User-Deb) · 12 novembre 2026**

[Télécharger le rapport PDF](ClamAV-Debian-BTS-SIO.pdf)

## Objectif

Installer un antivirus sur la VM utilisateur Debian et vérifier qu’il détecte une signature de test. FreshClam télécharge les signatures, tandis que le démon `clamd` les charge pour traiter les demandes d’analyse de `clamdscan`.

## Installation

Le compte `client` n’est pas autorisé à utiliser sudo. La session d’administration a été ouverte avec `su -`.

```bash
su -
apt update
apt install clamav clamav-daemon
```

Après le premier téléchargement des signatures, le démon a été démarré manuellement.

```bash
systemctl start clamav-daemon
clamscan --version
systemctl is-active clamav-freshclam clamav-daemon
journalctl -u clamav-freshclam --no-pager
```

Les deux services étaient actifs. FreshClam a téléchargé et validé les bases `daily.cvd` (28181), `main.cvd` (63) et `bytecode.cvd` (339). Le premier journal indique que le socket du démon était absent au moment du téléchargement. Le démarrage manuel a ensuite permis le test avec `clamdscan`. FreshClam recommandait la version 1.4.6 du moteur, alors que le paquet Debian installé était en 1.4.3. Les signatures ont bien été mises à jour.

![Console Debian montrant la version, les services actifs et le journal FreshClam](services.png)

## Test de détection

Le fichier EICAR officiel contient une signature de test inoffensive. Ces commandes reproduisent l’essai dans un dossier temporaire dédié.

```bash
dossier=$(mktemp -d)
chmod 755 "$dossier"
cd "$dossier"
printf '%s\n' 'fichier de controle clamav' > clamav-clean.txt
wget https://secure.eicar.org/eicar.com.txt
clamdscan --fdpass clamav-clean.txt eicar.com.txt
rm -- clamav-clean.txt eicar.com.txt
cd /
rmdir -- "$dossier"
exit
```

Sur la VM, le test a été réalisé dans `/tmp` avec `clamdscan clamav-clean.txt eicar.com.txt`. Le fichier témoin a été marqué `OK` et EICAR `Eicar-Test-Signature FOUND`. Le récapitulatif indique un fichier détecté. Les fichiers de test ont ensuite été supprimés. L’essai valide une analyse à la demande.

![Console Debian montrant le fichier sain et la détection EICAR](test.png)

## Sources

- [Guide ClamAV IT-Connect](https://www.it-connect.fr/guide-clamav-installer-et-configurer-un-antivirus-sur-linux/)
- [Wiki Debian ClamAV](https://wiki.debian.org/ClamAV)
