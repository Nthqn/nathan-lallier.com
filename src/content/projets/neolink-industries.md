---
titre: "NeoLink"
titreAccent: "Industries"
resume: "Refonte complète du SI d'une PME industrielle en croissance sur deux sites : réseau segmenté et redondé, Active Directory en tiering, PKI interne, accès distant, supervision et sauvegarde."
statut: "termine"
categorie: "Refonte de SI"
contexte: "Projet de groupe CESI FISA Informatique (UE 5.2), à trois"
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
  - { titre: "Scripts d'administration", url: "https://github.com/Nthqn/neolink-industries/tree/main/scripts", detail: "PowerShell et Bash" }
traduction:
  titre: "NeoLink"
  titreAccent: "Industries"
  resume: "Full IT system redesign for a growing two-site manufacturing SME: segmented and redundant network, tiered Active Directory, internal PKI, remote access, monitoring and backup."
  categorie: "IT system redesign"
  contexte: "CESI engineering group project (UE 5.2), team of three"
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

Le siège (10.1.0.0/16) et l'atelier (10.2.0.0/16) sont reliés par un tunnel IPsec. Au siège, deux pare-feu pfSense en CARP filtrent chaque VLAN. L'atelier dispose de son propre pare-feu et d'un contrôleur de domaine en lecture seule.

<div class="archi">
  <div class="archi-zone">
    <p class="archi-label">Siège · 10.1.0.0/16</p>
    <p class="archi-fw">SRV-FWL-1A / 1B (CARP)</p>
    <p class="archi-vm">SRV-DC-01, SRV-DC-02 · AD DS, DNS</p>
    <p class="archi-vm">SRV-ROOTCA, SRV-SUBCA · PKI</p>
    <p class="archi-vm">SRV-FILES-01, SRV-FILES-02 · DFS-N, DFS-R</p>
    <p class="archi-vm">SRV-DHCP-01, SRV-DHCP-02 · Kea HA</p>
    <p class="archi-vm">SRV-DOCKER · Zabbix, GLPI</p>
    <p class="archi-vm">SRV-BCK-01 · Veeam</p>
  </div>
  <p class="archi-link">VPN IPsec</p>
  <div class="archi-zone">
    <p class="archi-label">Atelier · 10.2.0.0/16</p>
    <p class="archi-fw">SRV-FWL-2A</p>
    <p class="archi-vm">SRV-DC-03 · RODC</p>
    <p class="archi-vm">SRV-DHCP-03</p>
    <p class="archi-vm">SRV-BCK-02 · copie hors site</p>
  </div>
</div>

## Décisions techniques

- Segmentation par VLAN métier, règles pare-feu fondées sur les groupes AD.
- Modèle d'administration en trois tiers, comptes séparés et LAPS.
- PKI à deux niveaux, racine hors ligne, certificats pour LDAPS, HTTPS et VPN.
- VPN nomade OpenVPN authentifié par certificat et par l'annuaire.
- Supervision Zabbix avec création automatique de tickets GLPI.
- Sauvegardes Veeam selon la règle 3-2-1-1-0, incrémentales toutes les 4 heures.
