# Wazuh-soc-Lab

Laboratoire SOC personnel avec Wazuh pour mettre en pratique les notions du cours Cisco Cybersecurity Operations Fundamentals (projet en cours).

> 🔄 **Projet personnel en cours** — laboratoire d'apprentissage de la détection d'incidents.

*English summary at the end of this page.*

## Objectif

Construire un laboratoire de détection à partir de Wazuh (SIEM open source) :
simuler des attaques, vérifier qu'elles sont détectées, puis analyser les alertes.
À terme, ajouter un module d'aide au tri des alertes en Python (apprentissage automatique).

## Architecture

Depuis décembre 2026, le serveur Wazuh ne tourne plus dans une machine virtuelle :
il est déployé en **conteneurs Docker** sur la machine hôte (voir [Migration vers Docker](docs/migration-docker.md)).

    Machine hôte (Windows)
    │
    ├── Docker Desktop (WSL2)
    │   └── Wazuh single-node : indexer + manager + dashboard (3 conteneurs)
    │            ▲  ports 1514 (journaux) et 1515 (enrôlement)
    │            │  ouverts uniquement pour le réseau des VM
    │            │
    └── VMware Workstation
        └── VM : Xubuntu + agent Wazuh (machine supervisée)
                 ▲
                 │ tentatives SSH manuelles
        Machine hôte (shell Windows)

## Environnement

| Élément | Détail |
|---|---|
| Serveur Wazuh | 4.14.11, déploiement officiel `wazuh-docker` (single-node) |
| Conteneurisation | Docker Desktop, moteur WSL2 |
| Hyperviseur (VM supervisée) | VMware Workstation, réseau NAT |
| Machine supervisée | Xubuntu 26.10 avec agent Wazuh 4.14 |
| Simulation des attaques | depuis la machine hôte, connexion SSH vers la machine cible |

### Pourquoi le passage à Docker

La première version utilisait l'image OVA officielle de Wazuh dans une VM dédiée.
Sur une machine de 16 Go de RAM, la VM serveur et la VM supervisée tournaient en même temps,
ce qui saturait la mémoire et l'espace disque. Les conteneurs partagent le noyau de l'hôte :
le serveur prend moins de place, démarre plus vite, et sa configuration est décrite dans des fichiers.

## Détections testées

| Scénario | Technique MITRE ATT&CK (étiquette Wazuh) | Résultat |
|---|---|---|
| Brute force sur SSH | T1110.001 – Password Guessing | ✅ Alerte générée (règles 5760, 5763) |
| Connexion réussie après plusieurs échecs | T1078 – Valid Accounts | ✅ Alerte générée (règle 40112) |
| Utilisation de sudo | T1548.003 – Sudo and Sudo Caching | ✅ Alerte générée |
| Modification de fichier surveillé (FIM en temps réel) | — | ✅ Alerte générée |

## État d'avancement

- ✅ Serveur Wazuh déployé (VM OVA, puis migré vers Docker)
- ✅ Agent installé sur une VM Xubuntu et connecté au serveur
- ✅ Détection du brute force SSH, de l'usage de sudo et des modifications de fichiers, avec correspondance MITRE ATT&CK
- ✅ Migration du serveur vers Docker
- ⏳ Réponse active (blocage automatique de l'IP après un brute force) : configurée, pas encore vérifiée
- ⏳ Ajout d'autres scénarios d'attaque
- ⏳ Règles de détection personnalisées
- ⏳ Module Python d'aide au tri des alertes (en développement, dépôt séparé à venir)

## Documentation

- [Migration du serveur Wazuh vers Docker](docs/migration-docker.md) : étapes, configuration de l'agent, problèmes rencontrés

## Auteur

ZOKOU Régis — étudiant en Master Cybersécurité et IA (ESATIC, Abidjan)

---

## English summary

Personal SOC lab built on Wazuh (open-source SIEM): simulate attacks, check that they are detected, analyse the alerts.

- **Server**: Wazuh 4.14.11, official `wazuh-docker` single-node deployment (indexer, manager, dashboard) on Docker Desktop (WSL2). It replaced the original OVA virtual machine in December 2026 to save RAM and disk space.
- **Monitored host**: Xubuntu 26.10 VM (VMware, NAT) running the Wazuh agent.
- **Tested detections**: SSH brute force (T1110.001), successful login after failures (T1078), sudo usage (T1548.003), real-time file integrity monitoring.
- **Next steps**: verify active response, more attack scenarios, custom rules, a Python alert-triage module (classic machine learning).

Details: [Docker migration notes](docs/migration-docker.md) (in French).
