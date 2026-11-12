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

## Test de détection à la demande

Le test a comparé un fichier texte ordinaire au fichier EICAR officiel, qui contient une signature de test inoffensive. Les deux fichiers ont été placés dans `/tmp`.

```bash
cd /tmp
clamdscan clamav-clean.txt eicar.com.txt
```

ClamAV a renvoyé `OK` pour le fichier témoin et `Eicar-Test-Signature FOUND` pour EICAR. Le récapitulatif indique un fichier détecté. Les deux fichiers de test ont ensuite été supprimés.

![Console Debian montrant les résultats du test manuel](test.png)

## Démarrage automatique

FreshClam fonctionnait lors du premier test. Son démarrage automatique a ensuite été activé. systemd a confirmé l’état `enabled` pour FreshClam et `clamav-daemon`.

```bash
systemctl enable --now clamav-freshclam
systemctl is-enabled clamav-freshclam clamav-daemon
```

## Protection en temps réel

ClamOnAcc surveille le dossier `/home/client/Downloads` et ses sous-dossiers. Le compte `clamav` est exclu pour éviter que les lectures du moteur déclenchent de nouvelles analyses. La limite `OnAccessMaxFileSize` de 5 Mo déjà définie sur la VM a été conservée.

Directives ajoutées dans `/etc/clamav/clamd.conf`.

```text
OnAccessIncludePath /home/client/Downloads
OnAccessExcludeUname clamav
OnAccessPrevention yes
```

Lors du premier essai, `clamd` ne pouvait pas lire le fichier à partir de son chemin. L’option `--fdpass` permet à ClamOnAcc de transmettre au démon le descripteur du fichier ouvert via le socket local. La surcharge a été enregistrée dans `/etc/systemd/system/clamav-clamonacc.service.d/fdpass.conf`.

```ini
[Service]
ExecStart=
ExecStart=/usr/sbin/clamonacc -F --fdpass --log=/var/log/clamav/clamonacc.log --move=/root/quarantine
```

```bash
systemctl restart clamav-daemon
systemctl daemon-reload
systemctl enable --now clamav-clamonacc
systemctl restart clamav-clamonacc
```

Après la correction, la tentative de lecture du fichier EICAR par le compte `client` a renvoyé « Opération non permise ». Le journal ClamOnAcc a enregistré `Eicar-Test-Signature FOUND` puis le déplacement du fichier vers `/root/quarantine`.

```bash
cd /home/client/Downloads
runuser -u client -- cat eicar-onaccess.txt
tail -n 3 /var/log/clamav/clamonacc.log
ls -l /root/quarantine
```

## Analyse hebdomadaire de /home

Le service réutilise `clamd` et consigne ses résultats dans le journal systemd. Le timer lance l’analyse chaque dimanche à 02 h 00, heure de la VM. `Persistent=true` permet de rattraper une exécution manquée au prochain démarrage.

`/etc/systemd/system/scan-home-hebdo.service`

```ini
[Unit]
Description=Weekly ClamAV scan of home directories
Requires=clamav-daemon.service
After=clamav-daemon.service

[Service]
Type=oneshot
Nice=19
ExecStart=/usr/bin/clamdscan --fdpass --infected /home
SuccessExitStatus=1
```

`/etc/systemd/system/scan-home-hebdo.timer`

```ini
[Unit]
Description=Run the weekly ClamAV home scan

[Timer]
OnCalendar=Sun 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now scan-home-hebdo.timer
systemctl list-timers scan-home-hebdo.timer
systemctl start scan-home-hebdo.service
journalctl -u scan-home-hebdo.service -n 9 --no-pager
systemctl is-enabled clamav-freshclam clamav-daemon clamav-clamonacc scan-home-hebdo.timer
```

Le lancement manuel s’est terminé avec succès et zéro fichier infecté. La prochaine exécution affichée était le dimanche 15 novembre 2026 à 02 h 00 CET. Les trois services ClamAV et le timer étaient activés au démarrage.

![Console Debian montrant la quarantaine EICAR, le timer, le résultat du scan et l’activation au démarrage](clamav-protection-console.png)

## Sources

- [Guide ClamAV IT-Connect](https://www.it-connect.fr/guide-clamav-installer-et-configurer-un-antivirus-sur-linux/)
- [Wiki Debian ClamAV](https://wiki.debian.org/ClamAV)
- [Fichier de test officiel EICAR](https://www.eicar.org/download-anti-malware-testfile/)
