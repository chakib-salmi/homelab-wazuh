# Homelab Wazuh : détection et réponse à un brute force SSH

> Lab personnel, en cours de réalisation.

## Objectif
Déployer un SIEM de zéro, écrire des règles de détection et automatiser une réponse.

## Environnement
- Hôte : Windows 11, Ryzen 7, 16 Go de RAM, VirtualBox
- Serveur : Ubuntu Server 24.04, Wazuh 4.14
- Cible : Ubuntu Server 24.04, agent Wazuh
- Attaquant : Kali Linux

## Avancement
- [ ] Déploiement du serveur Wazuh
- [ ] Connexion d'un agent
- [ ] Simulation d'un brute force SSH
- [ ] Règles de détection personnalisées (MITRE ATT&CK T1110)
- [ ] Blocage automatique de l'IP attaquante
- [ ] Playbook de réponse à incident
