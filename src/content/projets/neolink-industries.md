---
titre: "NeoLink"
titreAccent: "Industries"
resume: "Refonte complète du SI d'une PME industrielle en croissance sur deux sites : réseau segmenté et redondé, Active Directory en tiering, PKI interne, accès distant, supervision et sauvegarde."
statut: "termine"
categorie: "Refonte de SI"
contexte: "Projet de groupe CESI FISA, UE 5.2"
annee: 2026
ordre: 0
depot: "Nthqn/neolink-industries"
technologies: ["pfSense (CARP)", "VPN IPsec", "OpenVPN + LDAPS", "AD DS (tiering)", "RODC", "GPO", "PKI AD CS", "DFS-N / DFS-R", "Kea DHCP (HA)", "Zabbix", "GLPI", "Veeam", "Docker", "PowerShell"]
faits:
  - { label: "Périmètre", valeur: "2 sites, siège et atelier" }
  - { label: "Type", valeur: "Refonte de SI et maquette" }
  - { label: "Livrables", valeur: "DAT de 57 pages, 10 scripts" }
  - { label: "Objectif", valeur: "Sécurité et croissance" }
besoin: "Remplacer un réseau à plat et une administration fragile par un SI sécurisé, redondé et prêt à accueillir de nouveaux sites et salariés."
realisation: "Conception de l'architecture cible (DAT), puis maquette sur deux PC reliés en Ethernet pour valider les choix : pare-feu, AD, PKI, VPN, supervision et sauvegarde."
resultat: "Maquette fonctionnelle présentée en soutenance, avec démonstrations du tiering, du filtrage inter-VLAN, du VPN nomade, des certificats et des tickets automatiques."
documents:
  - { titre: "DAT complet", url: "/assets/docs/DAT-NeoLink-Industries.pdf", detail: "PDF · 3,9 Mo" }
  - { titre: "Réseau et filtrage", url: "/assets/docs/DAT-NeoLink-Industries.pdf#page=25", detail: "p. 25" }
  - { titre: "Règles de filtrage", url: "/assets/docs/DAT-NeoLink-Industries.pdf#page=51", detail: "p. 51" }
  - { titre: "Scripts", url: "https://github.com/Nthqn/neolink-industries/tree/main/scripts", detail: "GitHub" }
traduction:
  titre: "NeoLink"
  titreAccent: "Industries"
  resume: "Full IT system redesign for a growing two-site manufacturing SME: segmented and redundant network, tiered Active Directory, internal PKI, remote access, monitoring and backup."
  categorie: "IT system redesign"
  contexte: "CESI engineering group project, UE 5.2"
  faits:
    - { label: "Scope", valeur: "2 sites, head office and workshop" }
    - { label: "Type", valeur: "IT redesign and lab" }
    - { label: "Deliverables", valeur: "57-page architecture document, 10 scripts" }
    - { label: "Goal", valeur: "Security and growth" }
  besoin: "Replace a flat network and fragile administration with a secure, redundant IT system ready for new sites and staff."
  realisation: "Designed the target architecture (technical architecture document), then built a lab on two PCs linked by Ethernet to validate the choices: firewalls, AD, PKI, VPN, monitoring and backup."
  resultat: "Working lab presented at the final review, with demos of tiering, inter-VLAN filtering, remote VPN, certificates and automatic tickets."
proceduresLiees:
  - "windows/mise-en-place-du-modele-dadministration-en-tiers-tiering"
  - "pare-feu/segmentation-reseau-vlans-sur-pfsense"
  - "windows/deploiement-de-dfs-namespaces-et-dfs-replication"
  - "linux/deploiement-de-zabbix-conteneurise"
  - "linux/deploiement-de-glpi-conteneurise"
---

## Architecture

Deux sites reliés par un tunnel IPsec. Au siège, deux paires de pare-feu pfSense en CARP : la première protège le périmètre et la DMZ, la seconde filtre chaque VLAN. Les serveurs sont répartis sur deux hôtes Hyper-V, chaque rôle critique étant doublé d'une baie à l'autre. L'atelier dispose de son propre pare-feu, de deux accès Internet, d'un contrôleur de domaine en lecture seule et de la copie de sauvegarde hors site.

[![Schéma réseau : siège et atelier reliés par IPsec](../../assets/img/projets/neolink/reseau.png)](/assets/img/neolink/reseau.webp)

## Décisions techniques

- Segmentation par VLAN métier, règles pare-feu fondées sur les groupes AD.
- Modèle d'administration en trois tiers, comptes séparés et serveur de rebond unique.
- PKI à deux niveaux, racine hors ligne, certificats pour LDAPS, HTTPS et VPN.
- VPN nomade OpenVPN authentifié par certificat et par l'annuaire.
- Supervision Zabbix avec création automatique de tickets GLPI.
- Sauvegardes Veeam selon la règle 3-2-1-1-0, incrémentales toutes les 4 heures.
