# Wazuh-soc-Lab
Laboratoire SOC personnel avec Wazuh pour mettre en pratique les notions du cours Cisco Cybersecurity Operations Fundamentals (projet en cours)
# Laboratoire SOC avec Wazuh

> 🔄 **Projet personnel en cours** — laboratoire d'apprentissage de la détection d'incidents.

## Objectif

Construire un laboratoire de détection sur machines virtuelles, à partir de Wazuh (SIEM open source) :
simuler des attaques, vérifier qu'elles sont détectées, puis analyser les alertes.
À terme, ajouter un module d'aide au tri des alertes en Python (apprentissage automatique).

## Architecture

    Machine hôte (Windows, VMware Workstation)
    │
    ├── VM 1 : serveur Wazuh (collecte, analyse, tableau de bord)
    │        ▲
    │        │ envoi des journaux par l'agent
    │        │
    └── VM 2 : Xubuntu + agent Wazuh (machine supervisée)
             ▲
             │ tentatives SSH manuelles
    Machine hôte (shell Windows)

## Environnement

| Élément | Détail |
|---|---|
| Hyperviseur | VMware Workstation |
| Serveur Wazuh | version 4.14.11, Amazon Linux 2023.12.20261119|
| Machine supervisée | Xubuntu 26.10 avec agent Wazuh |
| Simulation des attaques | depuis la machine hôte, connexion distante via ssh sur la machine cible  |

## Détections testées

| Scénario | Technique MITRE ATT&CK | Résultat |
|---|---|---|
| Brute force sur SSH | T1110 – Brute Force | ✅ Alerte générée |
| Utilisation de sudo | T1548.003 – Sudo and Sudo Caching | ✅ Alerte générée |

## État d'avancement

- ✅ Serveur Wazuh déployé
- ✅ Agent installé sur une VM Xubuntu et connecté au serveur
- ✅ Détection du brute force SSH et de l'usage de sudo, avec correspondance MITRE ATT&CK
- ⏳ Ajout d'autres scénarios d'attaque
- ⏳ Règles de détection personnalisées
- ⏳ Module Python d'aide au tri des alertes

## Auteur

ZOKOU Régis — étudiant en Master Cybersécurité et IA (ESATIC, Abidjan)
