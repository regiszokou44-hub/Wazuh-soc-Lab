# Migration du serveur Wazuh vers Docker

Décembre 2026  passage d'une VM serveur (image OVA officielle) à un déploiement en conteneurs sur la machine hôte.

## 1. Préparer l'hôte (Windows + Docker Desktop)

L'indexer Wazuh (basé sur OpenSearch) exige `vm.max_map_count` ≥ 262144.
Avec Docker Desktop sur WSL2, ce réglage se place dans `%USERPROFILE%\.wslconfig` :

```ini
[wsl2]
kernelCommandLine = "sysctl.vm.max_map_count=262144"
```

Puis redémarrer WSL : `wsl --shutdown`, et relancer Docker Desktop.

## 2. Déployer Wazuh (single-node)

Déploiement officiel, même version que l'agent :

```powershell
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.11
cd wazuh-docker\single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

Le tableau de bord est accessible sur `https://localhost` (certificat auto-signé).
Les mots de passe par défaut du déploiement doivent être changés après la première connexion.

Arrêter sans perdre les données : `docker compose stop` (jamais `docker compose down -v`, qui supprime les volumes).

## 3. Ouvrir les ports pour l'agent, et seulement pour lui

L'agent, dans la VM, joint le manager via l'adresse de l'hôte sur le réseau NAT de VMware (VMnet8).
Règle de pare-feu Windows (PowerShell en administrateur), limitée au sous-réseau des VM :

```powershell
New-NetFirewallRule -DisplayName "Wazuh agent (VMnet8)" -Direction Inbound -Protocol TCP -LocalPort 1514,1515 -RemoteAddress 192.168.21.0/24 -Action Allow
```

## 4. Rattacher l'agent au nouveau serveur

Sur la VM Xubuntu :

-  Remplacer l'adresse du manager dans `/var/ossec/etc/ossec.conf` par l'adresse de l'hôte sur VMnet8 (ici `192.168.21.1`).
-  Vider `/var/ossec/etc/client.keys` : l'ancienne clé n'existe pas sur le nouveau serveur, l'agent se réenrôle automatiquement (port 1515).
-  Redémarrer l'agent : `sudo systemctl restart wazuh-agent`.
- Vérifier dans le tableau de bord que l'agent est **Active**, puis déclencher une alerte de test (par exemple quelques échecs SSH).


## 5. Problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| `docker compose` : « no configuration file provided » | commande lancée hors du dossier du projet | se placer dans `wazuh-docker\single-node` |
| `500 Internal Server Error ... dockerDesktopLinuxEngine` | moteur Docker non démarré (interface « Engine running » mais RAM à 0) | quitter Docker Desktop, `wsl --shutdown`, relancer, vérifier avec `docker info` |
| `New-NetFirewallRule` : accès refusé | PowerShell sans droits administrateur | relancer PowerShell en administrateur |

## 6. Ce qui change par rapport à la VM

- Serveur plus léger : plus de système invité complet à faire tourner à côté de la VM supervisée.
- Configuration reproductible : le déploiement est décrit dans les fichiers `docker-compose`.
- Point d'attention : les ports du manager sont exposés sur l'hôte ; la règle de pare-feu les limite au réseau des VM.
