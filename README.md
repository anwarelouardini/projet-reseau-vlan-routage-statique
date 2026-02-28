# 📡Projet Réseau - VLAN & Routage Statique
## 📄Description
Ce projet vise a concevoir et deployer une infrastructure reseau d'entreprise segmentée en utilisant des VLANs, le routage inter-VLAN (Router-on-a-Stick), l'EtherChannel et le routage statique. Le projet a été réalisé et testé avec Cisco Packet Tracer dans un cadre pédagogique. Il permet de séparer de trafic, d'interconnecter des réseaux locaux et distants, et d'administrer les équipements de manière centralisée.
## ✨Fonctionndalités
* Segmentation du réseau avec des VLANs (10, 20, 30, 50, 60)
* Routage inter-VLAN via **Router-on-Stick**
* Trunking 802.1Q
* Agrégation de liens avec EtherChannel (LACP)
* Routage statique entre plusieurs routeurs
* Accès distant aux réseaux PC7 et PC8
* VLAN d'administration pour la gestion des équipements
* Tests de connectivité documentés
* Topologie complète sous Cisco Packet Tracer
## 🔁Le processus
Le projet a été realisé en plusieurs étapes structurés. Tout d'abord, la planification de l'adressage IP a été faite pour définir les réseaux VLAN et les liaisons entre les routeurs. Ensuite la configuration des commutateurs a permis de créer les VLANs, de mettre en place le trunking et l'EthernChannel. Le routage inter-VLAN a été mis en place sur le routeur principal avec le Routeur-on-Stick. Après cela, des routes statistiques ont été configurées pour assurer la communication entre les sites distants. Enfin, des tests de validation ont été distants. Enfin, des tests de validation ont été effectués pour confirmer le bon fonctionnement de l'infrastrucutre.
## 🚦Démarrage du Projet
1. Ouvrir le fichier Packet Tracer : `packet_tracer/Projet_Reseau_VLAN_Routage_Statique.pkt`
2. Vérifier les configurations :
   * Switches (VLAN, trunk, EtherChannel)
   * Routeurs (interfaces, routage statique)

3. Lancer les tests de connectivité :
   * Inter-VLAN
   * Réseaux distants
   * VLAN de gestion
Les résultats des tests et les captures sont disponibles dans les dossiers `tests/` et `captures/`.
## 🛠️Outils utilisés
* Cisco Packet Tracer
* Equipements Cisco (Switch et Routeur)
* Git & GitHub
## 👤 Auteur
* **Nom** : EL OUARDINI Anwar
* **Formation** : Génie Informatique
* **Année** : 2025-2026

