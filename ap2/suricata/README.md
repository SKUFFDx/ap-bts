# AP2 — Déploiement et validation de Suricata

**BTS SIO SISR · 12 novembre 2026 · VM Proxmox 303 « Suricata »**

## Objectif

Installer un système de détection d’intrusion réseau (IDS), charger des signatures, créer une règle de démonstration et vérifier qu’une activité contrôlée produit une alerte. Suricata analyse les paquets visibles sur son interface et enregistre des événements. Dans cette configuration, il détecte ; aucun blocage IPS n’a été mis en place.

## Environnement

| Élément | Configuration observée |
|---|---|
| Virtualisation | Proxmox, VM 303 « Suricata » |
| Système | Ubuntu 26.04.1 LTS |
| Interface | `ens18` |
| Réseau virtuel | `vmbr2`, VLAN 300 |
| Adresse au moment des essais | `10.2.21.12/24`, attribuée par DHCP |
| Passerelle | `10.2.21.1` |
| Suricata | 8.0.3, paquet des dépôts Ubuntu |

La VM Wazuh est la VM 304. Aucune modification n’a été effectuée sur celle-ci. Le VLAN 300 a été choisi par l’utilisateur pour la VM 303.

## 1. Rétablissement du réseau de la VM

L’interface était configurée en adresse locale uniquement et ne disposait pas de route par défaut. Après avoir ajouté le tag VLAN 300 à la carte réseau de la VM 303 dans Proxmox, le profil Ubuntu a été réglé en DHCP :

```bash
sudo nmcli connection modify netplan-ens18 ipv4.method auto
sudo nmcli connection up netplan-ens18
ip a
ip route
```

La VM a reçu `10.2.21.12/24` et la passerelle `10.2.21.1`. Cette adresse peut changer : la règle locale ci-dessous en dépend.

## 2. Installation

```bash
sudo apt update
sudo apt install suricata jq
```

L’installation provient des dépôts Ubuntu ; `jq` était déjà installé. La liste des paquets a été actualisée, sans mise à niveau générale du système.

## 3. Configuration et signatures

Une copie du fichier d’origine a été conservée, puis l’interface par défaut `eth0` a été remplacée par `ens18` :

```bash
sudo cp /etc/suricata/suricata.yaml /etc/suricata/suricata.yaml.ap2-backup
sudo sed -i 's/interface: eth0/interface: ens18/g' /etc/suricata/suricata.yaml
sudo suricata-update
sudo systemctl start suricata
systemctl status suricata
```

`suricata-update` a téléchargé les règles Emerging Threats Open et terminé son test. Le service a été observé **active (running)** et activé au démarrage.

## 4. Règle locale et validation

La règle suivante a été enregistrée dans `/etc/suricata/rules/local.rules` :

```text
alert icmp 10.2.21.12 any -> any any (msg:"ap2 icmp test"; itype:8; sid:1000001; rev:1;)
```

Une seconde règle a été ajoutée pour le test entrant depuis la VM Debian 305 (`10.2.21.8`) vers la VM Suricata :

```text
alert icmp 10.2.21.8 any -> 10.2.21.12 any (msg:"ap2 incoming icmp"; itype:8; sid:1000002; rev:1;)
```

Ces règles de démonstration détectent des requêtes ICMP echo ; elles ne qualifient pas un ping d’attaque et dépendent des adresses DHCP observées. Le fichier a été ajouté à la liste `rule-files` de `/etc/suricata/suricata.yaml`, en conservant `suricata.rules`.

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo systemctl restart suricata
```

Le test de configuration a indiqué que la configuration était chargée avec succès avant le redémarrage.

![Service actif, règles locales et journal EVE](03-service-regles.png)

## 5. Test contrôlé réalisé

Depuis la VM Suricata, deux requêtes ont été envoyées à la passerelle du laboratoire :

```bash
ping -c 2 10.2.21.1
sudo tail /var/log/suricata/fast.log
```

Résultat observé : **2 paquets transmis, 2 réponses reçues**, puis deux alertes `ap2 icmp test` dans `fast.log`, de `10.2.21.12` vers `10.2.21.1`. Cela valide la capture et la règle pour ce trafic sortant précis.

### Test entrant depuis une autre VM

Après ajout de la seconde règle, la configuration a été à nouveau validée et le service redémarré. Depuis la VM Debian 305, à l’adresse `10.2.21.8`, le test suivant a été exécuté :

```bash
ping -c 2 10.2.21.12
```

Les deux requêtes ont reçu une réponse. Sur la VM Suricata, `sudo tail /var/log/suricata/fast.log` a ensuite affiché **deux alertes `ap2 incoming icmp`**, de `10.2.21.8` vers `10.2.21.12`. Le service a ensuite été vérifié actif avec `systemctl is-active suricata`.

![Deux pings réussis depuis la VM Debian 305](01-ping-vm305.png)

![Deux alertes entrantes dans le journal Suricata](02-alertes-suricata.png)

## Journaux et exploitation

- `/var/log/suricata/fast.log` : résumé lisible des alertes.
- `/var/log/suricata/eve.json` : journal d’événements structurés. Sa présence et sa mise à jour ont été observées ; un outil de visualisation peut exploiter ces événements.
- `sudo systemctl status suricata` : état du service.

Suricata n’a pas été configuré pour transférer ses événements à Wazuh. Une intégration future peut permettre de les afficher dans le tableau de bord Wazuh, après configuration et vérification de l’agent et de la collecte. La visibilité sur le trafic entre les autres VM n’a pas été configurée et fera l’objet d’un choix ultérieur.

## Sources

- [Documentation Suricata 8.0.3 — sortie EVE JSON](https://docs.suricata.io/en/suricata-8.0.3/output/eve/eve-json-output.html)
- [Documentation Wazuh — intégration de Suricata](https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html)

## Campagne de validation du 3 décembre 2026

Les essais se déroulent sur le VLAN 300. Kali Linux (`10.2.21.14`) sert de client de test. La VM Suricata (`10.2.21.12`) surveille son interface `ens18` et héberge le portail Flask. Grafana et Loki sont hébergés sur `10.2.21.13`.

### Détection ICMP depuis Kali

Le SID `1000101` (« LAB - ICMP Reconnaissance Detected ») surveille les requêtes ICMP Echo Request à destination de `$HOME_NET`, avec un seuil configuré à cinq requêtes en dix secondes par IP source. Le test Kali → Suricata a produit des alertes visibles dans Grafana. Il valide la chaîne `eve.json` → Grafana Alloy → Loki → Grafana pour les événements ICMP.

### Portail Flask et vérification des réponses HTTP

Le portail de test Intranet Cambodia utilise Flask 3.1.3. Il écoute sur `10.2.21.12:8080`, avec le mode debug désactivé. À ce stade, le portail est lancé manuellement et dépend du terminal qui l’exécute.

Un accès depuis Kali et une capture locale sur `ens18` avec `tcpdump` ont confirmé la séquence suivante.

| Heure | Réponse observée | Résultat |
|---|---|---|
| 11:32:37 | HTTP 401 | Connexion refusée |
| 11:32:43 | HTTP 200 | Connexion réussie |
| 11:32:51 | HTTP 401 | Connexion refusée |

Cette séquence établit que la sonde voit les réponses de l’application. Le formulaire utilise HTTP en clair, ce qui expose les données d’authentification à la capture sur ce segment. Le tableau reprend uniquement les statuts et horaires observés.

### Détection des échecs répétés avec le SID 1000103

La règle locale `1000103` (révision 1) inspecte les réponses HTTP établies du portail vers Kali et sélectionne le code `401`. Le seuil configuré est de cinq réponses en soixante secondes par adresse IP de destination, qui correspond ici au client. Les adresses de la règle sont celles du laboratoire lors du test.

Extrait de `/var/log/suricata/fast.log` le 3 décembre 2026 à 11:49:41.

```text
[1:1000103:1] LAB - HTTP Brute Force Detected [Priority: 1] {TCP} 10.2.21.12:8080 -> 10.2.21.14:53286
```

L’ordre serveur → client dans l’alerte correspond au sens des réponses HTTP inspectées. Le journal confirme le déclenchement de la signature. Un statut `401` indique un refus d’authentification et peut aussi résulter d’erreurs de saisie légitimes.

### Limites et prochaines étapes

- La VM Suricata voit le trafic de sa propre interface. Le test RDP a confirmé que le port TCP 3389 de Windows 11 était accessible depuis Kali. La détection des échanges entre Kali, Windows et Active Directory reste à valider avec une architecture qui donne à la sonde la visibilité nécessaire.
- Vérifier le SID `1000103` dans `eve.json`, puis dans Grafana Explore via Loki, sur une période couvrant le test. Après validation, ajouter un panneau comptant les alertes par minute et utiliser le SID pour isoler les événements du scénario.
- Étudier le passage en IPS dans le laboratoire et valider séparément un éventuel blocage. L’action actuelle est une alerte IDS déclenchée sur la réponse HTTP. Une politique de blocage des requêtes suivantes et un test dédié restent à mettre en place.
