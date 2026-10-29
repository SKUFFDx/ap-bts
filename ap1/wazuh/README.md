# Wazuh — AP1

## Objectif

Mettre en service une plateforme de supervision de sécurité **Wazuh** sur un serveur **Debian**, puis connecter un poste **Windows** en tant qu'agent.

> **Compte rendu établi à partir des commandes, sorties et captures observées pendant le dépannage (29 octobre 2026).** Les étapes initiales d'installation des paquets ne sont pas toutes disponibles dans l'historique : elles ne sont donc pas inventées.

## Architecture

```text
Poste Windows (Wazuh Agent / WazuhSvc)
           |
           | TCP 1514 (connexion observée dans ossec.log)
           v
Serveur Debian — 10.2.21.7
  ├── wazuh-manager : collecte et analyse
  ├── wazuh-indexer : stockage et indexation
  ├── wazuh-dashboard : interface web HTTPS
  └── API Wazuh Manager : HTTPS 127.0.0.1:55000
```

Le serveur Debian a été administré en SSH et le poste Windows avec PowerShell administrateur.

## 1. Diagnostic du serveur Debian

### Symptômes

- Le Dashboard affichait **« Error checking available updates: Service Unavailable »**.
- Les journaux de l'indexer signalaient **« No space left on device »** et un blocage en lecture seule de `.kibana_1` dû au seuil d'occupation du disque.
- `df -h` indiquait **`/dev/sda1` : 48 Go, 100 % utilisés**.

### Recherche de l'origine

L'analyse de l'espace occupé avec `du` a montré environ :

| Emplacement | Taille observée |
|---|---:|
| `/var/ossec` | 40 Go |
| `/var/ossec/queue/vd_updater` | 31 Go |
| `/var/ossec/queue/vd` | 8,1 Go |

Ces répertoires étaient liés à la mise à jour et aux données de détection de vulnérabilités. De l'espace a été récupéré pendant le dépannage, mais **la commande exacte de nettoyage et le nouvel état de `df -h` ne sont pas documentés ici**. Ne pas supprimer aveuglément ces répertoires en production : identifier d'abord les fichiers, préserver les données nécessaires et consulter la procédure adaptée à la version installée.

### Vérification du manager

```bash
systemctl status wazuh-manager --no-pager
```

**Résultat observé :** `active (running)`, avec les processus Python de l'API.

## 2. Restauration du Dashboard et de sa connexion API

Après récupération du Dashboard, l'interface affichait :

- **« No API connections. Add a new one. »**
- **« Please set up API credentials. »**

### Diagnostic

```bash
cat /usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml
ls -lah /usr/share/wazuh-dashboard/data/wazuh/config/
```

**Résultat :** le fichier `wazuh.yml` existait, mais était **vide (0 octet)**.

### Test de l'API

```bash
curl -k https://127.0.0.1:55000
```

Réponse :

```json
{"title":"Unauthorized","detail":"No authorization token provided"}
```

Cette réponse montre que l'API HTTPS répond, mais refuse une requête non authentifiée. L'option `-k` désactive la vérification du certificat TLS pour ce test local ; éviter son usage systématique.

### Récupération des identifiants existants

L'archive d'installation était présente :

```text
/root/wazuh-install-files.tar
```

Liste du contenu :

```bash
tar -tf /root/wazuh-install-files.tar
```

Elle contenait notamment `wazuh-install-files/wazuh-passwords.txt` ainsi que des certificats et clés. La section des utilisateurs API mentionnait **`wazuh`** et **`wazuh-wui`**. Le mot de passe `wazuh-wui` a été récupéré **localement**, sans être communiqué dans la conversation ni stocké dans ce dépôt.

> **Sécurité :** ne jamais ajouter `wazuh-passwords.txt`, les fichiers `.key`, les mots de passe API ou les clés privées au dépôt Git.

### Reconstruction du fichier de connexion

Fichier modifié :

```text
/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml
```

Structure renseignée :

```yaml
hosts:
  - default:
      url: https://127.0.0.1
      port: 55000
      username: wazuh-wui
      password: "<MOT_DE_PASSE_API_LOCAL_NON_PUBLIE>"
      run_as: false
```

Puis redémarrage :

```bash
systemctl restart wazuh-dashboard
```

**Résultat confirmé par l'utilisateur :** le Dashboard fonctionnait à nouveau. Adresse utilisée : `https://10.2.21.7`.

## 3. Dépannage de l'agent Windows

### Vérification du service

Dans **PowerShell en administrateur** :

```powershell
Get-Service -Name WazuhSvc
```

**État initial :** `Stopped`. Une première tentative de `Start-Service -Name WazuhSvc` n'a pas permis de maintenir le service en marche.

### Analyse des logs

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 30
```

Erreurs observées :

```text
ERROR: (4112): Invalid server address found: '0.0.0.0'
ERROR: (1215): No client configured. Exiting.
```

**Cause :** l'adresse du serveur dans la configuration de l'agent était `0.0.0.0`, et non l'adresse réelle du manager.

### Correction de la configuration

```powershell
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

Dans la section `<client><server>`, correction de l'adresse :

```xml
<client>
  <server>
    <address>10.2.21.7</address>
  </server>
</client>
```

Cet extrait montre **uniquement le champ modifié** : conserver les autres paramètres existants du fichier (port, protocole, etc.).

### Démarrage et vérification

```powershell
Start-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
```

**Résultat :** `Running`.

Lecture des dernières lignes :

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 20
```

Messages de succès observés :

```text
INFO: (4102): Connected to the server ([10.2.21.7]:1514/tcp).
INFO: Agent is now online. Process unlocked, continuing...
INFO: Security Configuration Assessment scan finished. Duration: 24 seconds.
```

Les journaux montraient aussi le démarrage de la surveillance d'intégrité des fichiers (**FIM**) et du module **syscollector**.

## 4. Supervision supplémentaire : Active Directory et Debian (29 octobre 2026)

En complément du poste Windows initial, **l'utilisateur a installé des agents Wazuh** sur :

- **Le serveur Windows hébergeant Active Directory (AD)**, pour le superviser depuis le Dashboard Wazuh.
- **Une machine Debian**, également équipée d'un agent Wazuh pour la supervision depuis le Dashboard.

Ces deux installations ont été confirmées par l'utilisateur. Il s'agit bien **d'agents Wazuh installés sur les machines**, et non de simples comptes utilisateurs ajoutés à l'interface.

### Fonctionnement

Chaque agent collecte les informations et événements configurés sur son hôte et les transmet au **Wazuh Manager**. Le Dashboard centralise la consultation des agents, alertes et données de sécurité. Pour le contrôleur de domaine AD, la présence d'un agent ne prouve pas à elle seule que tous les journaux spécifiques à Active Directory sont collectés : cela dépend de sa configuration.

### Contrôles utiles

Sur le **serveur Debian hébergeant le manager** :

```bash
/var/ossec/bin/agent_control -l
```

Sur la **machine Debian supervisée** :

```bash
sudo systemctl status wazuh-agent --no-pager
```

Sur le **serveur Windows AD** (PowerShell administrateur) :

```powershell
Get-Service -Name WazuhSvc
```

Dans le **Dashboard Wazuh**, ouvrir la liste des agents et contrôler que les hôtes AD et Debian apparaissent avec le statut **Active**.

### Preuves et détails à compléter

Les commandes exactes d'installation et d'enrôlement, les noms d'hôtes, les versions, les identifiants d'agents et les captures de ces deux nouveaux systèmes n'ont pas été fournis. Leur installation est donc documentée comme **déclarée par l'utilisateur** ; leur statut effectif dans le Dashboard reste **à confirmer par capture ou commande**.

Captures recommandées : liste des agents montrant les machines Windows AD et Debian, page de détails de chaque agent et, si configurés, exemples d'événements collectés. Masquer toute information sensible avant publication.

## 5. Résultat final

| Élément | État confirmé |
|---|---|
| Wazuh Manager sur Debian | Actif (`active (running)`) |
| Wazuh Dashboard | Fonctionnel, confirmé par l'utilisateur |
| API Wazuh Manager | Répond sur `127.0.0.1:55000` |
| Service Windows `WazuhSvc` | `Running` |
| Connexion agent → manager | Connecté à `10.2.21.7:1514/tcp` |
| Agent en ligne | Confirmé dans `ossec.log` |
| Statut **Active** dans la liste des agents du Dashboard | **À vérifier** : pas de capture de cette page fournie |

## 6. Captures d'écran — preuves de réalisation

Quatre captures ont été fournies pendant le dépannage. Elles montrent :

1. **Service Windows arrêté** — `Get-Service -Name WazuhSvc` → `Stopped`.
2. **Service toujours arrêté après première tentative** — `Start-Service` puis `Get-Service` → `Stopped`.
3. **Erreur de configuration** — journal `ossec.log` avec `Invalid server address found: '0.0.0.0'` et `No client configured`.
4. **Service démarré** — `Get-Service` → `Running`.
5. **Connexion validée** — journal montrant `Connected to the server`, `Agent is now online` et la fin du scan SCA.

Les captures d'origine ont été partagées dans la conversation de dépannage ; **elles ne sont pas encore déposées dans le répertoire GitHub**. Pour les ajouter, placer des fichiers PNG expurgés dans `ap1/wazuh/screenshots/` (par exemple `01-service-stopped.png`, `02-invalid-server-address.png`, `03-service-running.png`, `04-agent-online.png`), puis insérer les liens Markdown correspondants ici. Ne pas inventer de capture du Dashboard si elle n'a pas été prise.

## 7. Commandes de contrôle utiles

**Debian**

```bash
systemctl status wazuh-manager --no-pager
systemctl status wazuh-indexer --no-pager
systemctl status wazuh-dashboard --no-pager
df -h
curl -k https://127.0.0.1:55000
/var/ossec/bin/agent_control -l
```

**Windows (PowerShell administrateur)**

```powershell
Get-Service -Name WazuhSvc
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 20
Select-String -Path "C:\Program Files (x86)\ossec-agent\wazuh-agent.state" -Pattern "^status"
```

## 8. Points de vigilance

- Surveiller régulièrement l'espace disque pour éviter un nouveau blocage de l'indexer.
- Vérifier le statut de l'agent dans **Agents management → Summary** du Dashboard.
- Conserver l'archive contenant les secrets **hors du dépôt** et avec des permissions restrictives.
- Préférer des certificats TLS validés aux tests `curl -k`.
- Éviter toute modification destructive des files de vulnérabilités sans sauvegarde et procédure vérifiée.

## Références

- [Architecture Wazuh](https://documentation.wazuh.com/current/getting-started/architecture.html)
- [Vérifier la connexion d'un agent](https://documentation.wazuh.com/current/user-manual/agent/agent-management/agent-connection.html)
- [Dépannage de l'enrôlement des agents](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/troubleshooting.html)
