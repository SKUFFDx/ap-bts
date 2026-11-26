# Supervision de l’infrastructure avec Grafana

Dans le cadre de l’E5 BTS SIO, Grafana centralise deux vues complémentaires : les événements des machines supervisées par Wazuh et les détections réseau observées par Suricata.

| Composant | Adresse du lab | Fonction |
|---|---|---|
| Grafana / Loki (VM 307) | `10.2.21.13` | Consultation et stockage des journaux réseau |
| Wazuh (VM 304) | `10.2.21.7` | Alertes des agents et état des machines |
| Suricata / Alloy (VM 303) | `10.2.21.12` | Capture réseau et transmission des journaux EVE |

## Installation de Grafana et Loki

Sur la VM Grafana, sous Debian 12, passer en root avec `su -` :

```bash
apt update
apt install -y curl gnupg ca-certificates
install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://apt.grafana.com/gpg.key | gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
echo 'deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main' > /etc/apt/sources.list.d/grafana.list
apt update
apt install -y grafana loki
systemctl daemon-reload
systemctl enable --now grafana-server loki
systemctl is-active grafana-server loki
curl -fsS http://127.0.0.1:3100/ready
```

Grafana **13.3.1** a été installé et écoute sur le port **3000**. Loki **3.7.10** utilise `/etc/loki/config.yml`. Le retour `ready` confirme qu’il est prêt. L’interface Grafana est accessible à l’adresse `http://10.2.21.13:3000`.

## Connexion à Wazuh

Installer le plugin communautaire **Wazuh** d’Arman Feyzi (version **0.2.13** utilisée), puis ajouter une source **Wazuh** dans **Connections → Data sources**.

| Réglage | Valeur utilisée |
|---|---|
| Manager URL | `https://10.2.21.7:55000` |
| Indexer URL | `https://10.2.21.7:9200` |
| Compte API | `wazuh-wui` |
| Compte Indexer | `admin`, utilisé pour la validation dans le lab |
| TLS | Certificats autosignés dans le lab, option **Skip TLS verify** utilisée |

Les mots de passe API et Indexer sont distincts. Le bouton **Save & test** a validé la connexion. Voir aussi [l’installation et le déploiement des agents Wazuh](../../ap1/wazuh/).

### Résolution du refus de connexion sur le port 9200

Le service `wazuh-indexer` était actif mais n’écoutait que sur `127.0.0.1:9200`. Depuis une autre VM, la connexion TCP était refusée. Sur la VM Wazuh, l’écoute de l’API HTTP a été étendue à l’IP du serveur tout en conservant l’accès local. Dans `/etc/wazuh-indexer/opensearch.yml` :

```yaml
http.bind_host: ["127.0.0.1", "10.2.21.7"]
```

Après redémarrage de `wazuh-indexer`, la commande suivante a renvoyé **HTTP 200** depuis la VM Grafana. `curl` demande le mot de passe Indexer séparément et `-k` sert au diagnostic avec les certificats autosignés du lab.

```bash
curl -k -i --connect-timeout 5 -u admin https://10.2.21.7:9200/
```

Dans Grafana, l’URL de l’Indexer doit désigner `10.2.21.7` : `127.0.0.1` désigne la VM Grafana elle-même. Restreindre l’accès au port 9200 aux clients autorisés sur le réseau de supervision.

## Envoi des événements Suricata vers Loki

Sur la VM Suricata, le test `curl -fsS http://10.2.21.13:3100/ready` a renvoyé `ready`. Ajouter le dépôt Grafana sur cette VM, puis installer le paquet `alloy`. Le dépôt configuré sur la VM Grafana ne s’applique pas à la VM Suricata. Voir [la procédure d’installation d’Alloy sur Debian](https://grafana.com/docs/alloy/latest/set-up/install/linux/).

Exemple minimal correspondant au flux EVE, dans `/etc/alloy/config.alloy` :

```alloy
loki.source.file "suricata" {
  targets = [{
    __path__ = "/var/log/suricata/eve.json",
    job      = "suricata",
    host     = "suricata",
  }]

  tail_from_end = true
  forward_to   = [loki.write.local.receiver]
}

loki.write "local" {
  endpoint {
    url = "http://10.2.21.13:3100/loki/api/v1/push"
  }
}
```

`tail_from_end` évite de réimporter tout le journal existant lors de la première lecture sans position enregistrée. Contrôler les droits de lecture et valider la configuration avant de redémarrer :

```bash
runuser -u alloy -- test -r /var/log/suricata/eve.json && echo "Lecture OK"
alloy validate /etc/alloy/config.alloy && systemctl restart alloy
```

Dans Grafana, ajouter une source **Loki** nommée **Suricata-Loki**, avec l’URL `http://127.0.0.1:3100`, puis cliquer sur **Save & test**. Cette URL est locale parce que Grafana et Loki tournent sur la même VM. Alloy, sur une autre VM, utilise l’IP réseau et le chemin d’envoi `/loki/api/v1/push`.

Dans **Explore**, sélectionner **Suricata-Loki**, puis lancer en mode **Code** :

```logql
{job="suricata"} | json | event_type="alert" | __error__=""
```

Pour consulter les anomalies de protocole séparément, remplacer `event_type="alert"` par `event_type="anomaly"`. Voir [le déploiement de Suricata et ses captures](../suricata/).

## Tableaux de bord et résultats observés

- **Suricata — Supervision réseau** : évolution des alertes, signatures et tableau des IP sources. Le nombre associé à une IP compte les détections liées au trafic issu de cette IP sur la période. Une même signature peut se répéter sur une même connexion.
- **Infrastructure BTS — Surveillance essentielle** : état des agents, dernières alertes Wazuh avec leurs descriptions et détections Suricata avec source, destination et signature.
- Le tableau Wazuh affichait notamment **SRV-AD** et **client** actifs et **deb-user** déconnecté. Des événements de connexion et de fermeture de session du serveur AD étaient visibles.
- Dans Suricata, les signatures `2221050` et `2221010` ont été observées sur des échanges entre Alloy et Loki. Les ports et les signatures permettent de reconnaître ce trafic de collecte lors du tri.
- Les modèles Wazuh importés affichaient `Datasource wazuh was not found` : ils référençaient l’UID `wazuh`, alors que la source de ce lab a l’UID `bg4rz89ca4c1sa`. Le dashboard commun utilise directement l’UID réel de chaque source et a affiché des données issues de Wazuh et de Loki.

Les rôles **AD DS** et **DNS** ont été observés sur SRV-AD. Le tableau documenté ici couvre les événements Wazuh et Suricata effectivement vus dans Grafana.
