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


## Réseau du lab
Le serveur a deux cartes réseau : le NAT pour accéder à Internet, et un réseau privé hôte pour l'administration et les échanges entre les VM.

![Réseau du serveur](captures/01-reseau-nat-hostonly.png)

L'administration se fait à distance, en SSH.

![Connexion SSH](captures/03-connexion-ssh.png)

## Difficultés rencontrées
**Pas d'adresse IP en mode pont sur le Wi-Fi.** La VM ne recevait rien du DHCP. J'ai remplacé le pont par deux cartes : NAT et réseau privé hôte. Le lab est aussi isolé du réseau domestique.

![VM sans adresse IP](captures/02-probleme-pont-wifi.png)
