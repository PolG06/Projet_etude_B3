# Inventaire infra Althea

Arborescence de l'infrastructure d'Althea Systems, classée **par site** (Paris, Genève, OVH Site 1, OVH Site 2). Chaque machine a sa fiche : ce qu'elle fait, la technologie choisie, ses ressources et leur justification, et où elle est redondée.

La page a sept onglets :

- **Inventaire** : les serveurs par site, avec leur fiche.
- **Schéma** : le schéma d'architecture dessiné dans draw.io.
- **Postes clients** : les logiciels **ajoutés** par Althea sur les postes d'accès (portables de Paris, clients légers de Genève) et dans les sessions VDI, avec pour chacun à quoi il sert, comment il est installé, configuré et mis à jour. Deux rubriques à part : les **applications web** (tout ce qui s'utilise par le navigateur, pour les utilisateurs et pour les équipes techniques, avec où y accéder), et ce qui est **retiré de Windows** dans le modèle VDI, avec la raison.
- **Serveurs physiques** : les machines physiques de chaque site (Paris, Genève…) avec leurs ressources, leurs disques, leur réseau, le cluster dont elles font partie et un commentaire sur ce qu'elles font. La fiche liste aussi ce qui tourne dessus, d'après `infra.csv`.
- **Réseau** : le schéma réseau (pare-feu, switches de cœur, un switch, une borne Wi-Fi et une imprimante par service, Genève, OVH), le **plan d'adressage** de chaque site (VLAN, réseau, passerelle, DHCP, usage, et les machines de chaque VLAN d'après `infra.csv`), et la liste des **équipements réseau**.
- **Adressage IP** : le plan d'adressage complet. Un tableau donne l'adresse de chaque serveur (Paris, Genève et OVH), de chaque pare-feu, switch, borne Wi-Fi, PDU, onduleur, imprimante et téléphone de standard, avec son adresse d'administration à distance, ainsi que les plages automatiques (DHCP) des portables, clients légers, sessions VDI, iPhones et réseaux Wi-Fi. Pour chaque ligne : adresse ou plage, masque, VLAN, type, équipement, nombre prévu et capacité, usage. En dessous : le tableau des VLAN (réseau, masque, nombre d'adresses, passerelle, plage DHCP, usage) et l'explication du découpage.
- **Équipements et abonnements** : deux tableaux pour préparer le devis. Le premier liste tout le **matériel et les licences achetés une fois** (serveurs, pare-feux, switches, bornes, câbles, baies, onduleurs, téléphones, portables, clients légers, imprimantes…), le second tous les **abonnements** (liens opérateurs, OVHcloud, protections Fortinet et Stormshield, logiciels, forfaits mobiles, trunks SIP…). Pour chaque ligne : quantité, référence, prix unitaire et total, site et emplacement, ce à quoi elle est reliée et à quoi elle sert. Filtres par site et par type, recherche, et totaux (achats, abonnements par an et par mois, coût sur 5 ans).

Le dépôt contient ces fichiers :

| Fichier | Rôle |
|---|---|
| `index.html` | La page. Vous n'avez pas besoin d'y toucher. |
| `infra.csv` | **Les machines** : une ligne par serveur, VM, conteneur ou service. |
| `vlans.csv` | **Les VLAN** de chaque site : numéro, nom, réseau, passerelle, DHCP, usage (plan d'adressage en 10.0.0.0/8). |
| `infra-shema.drawio.svg` | **Le schéma d'architecture**, modifiable dans draw.io. |
| `postes.csv` | **Les logiciels des postes clients** : une ligne par agent ou logiciel. |
| `physiques.csv` | **Les serveurs et équipements physiques** : une ligne par machine. |
| `reseau.csv` | **Les équipements réseau** : switches, bornes Wi-Fi, imprimantes, pare-feu, avec leurs liaisons et leurs VLAN. |
| `reseau-shema.drawio.svg` | **Le schéma réseau**, modifiable dans draw.io. |
| `adressage.csv` | **Le plan d'adressage IP** : une ligne par adresse fixe, adresse virtuelle ou plage d'adresses. |
| `equipements.csv` | **Les achats et les abonnements** : une ligne par article, avec quantité, prix et utilité. |
| `README.md` | Ce mode d'emploi. |

Chaque onglet a sa propre adresse : `…/#inventaire`, `…/#schema`, `…/#postes`, `…/#physiques`, `…/#reseau`, `…/#adressage`, `…/#equipements`. Pratique pour envoyer directement le schéma à quelqu'un.

## Publier sur GitHub Pages

1. Créez un dépôt sur GitHub et déposez-y tous les fichiers (**Add file > Upload files**, puis **Commit changes**).
2. **Settings > Pages** : choisissez **Deploy from a branch**, la branche `main`, le dossier `/ (root)`, puis **Save**.
3. Une à deux minutes plus tard, la page est en ligne sur `https://<votre-compte>.github.io/<nom-du-dépôt>/`.

## Modifier les données

Ouvrez `infra.csv` dans Excel, LibreOffice Calc, ou directement dans l'éditeur de GitHub (icône crayon). **Une ligne = un élément.**

| Colonne | Contenu |
|---|---|
| `id` | Identifiant court et unique, sans espace (ex. `dc-dns`). Sert à rattacher les éléments entre eux. |
| `parent` | `id` de l'élément qui le contient. Exemple : `awx` a pour parent `k8s-paris`, le cluster qui le fait tourner. Vide pour un élément placé directement dans un site. |
| `site` | Site de l'élément : `Paris`, `Genève`, `OVH Site 1`, `OVH Site 2`… À remplir seulement pour les éléments sans parent (les autres prennent le site de leur parent). |
| `nom` | Nom affiché. |
| `type` | Un de ces mots : `physique`, `hyperviseur`, `vm`, `cluster`, `conteneur`, `service`, `groupe`. |
| `fonction` | Ce que fait la machine. |
| `technologie` | Technologie retenue et pourquoi. |
| `vlan` | Numéro du ou des VLAN de la machine. Plusieurs VLAN : séparez-les par `\|` (le premier est affiché dans l'arbre). Le nom et le réseau du VLAN viennent de `vlans.csv`. |
| `ip` | Adresse IP. Plusieurs interfaces : `admin: 10.10.10.21 \| cluster: 10.10.71.21 \| idrac: 10.10.10.121` (la première IP est affichée dans l'arbre). |
| `vcpu`, `ram`, `stockage` | Ressources en nombres : vCPU (threads pour un serveur physique), RAM en Go, stockage total en Go. |
| `justif_ressources` | Pourquoi ces quantités de ressources. Affiché sous les ressources dans la fiche. |
| `reseau` | Informations réseau. |
| `replique_de` | Pour une machine de secours : `id` de la machine qu'elle redonde. La page affiche alors « Réplique de… » d'un côté et « Redondé sur… » de l'autre, avec un lien entre les deux. |
| `redondance` | Comment l'élément est redondé (réplication, fréquence…). |
| `note` | Remarque libre. |
| `cluster` | Facultatif. `id` du cluster dont la VM fait partie quand ses VM sont sur plusieurs hyperviseurs (ex. `wazuh-paris`). Chaque VM reste rangée sous son hyperviseur et porte l'étiquette « Membre de… » ainsi que la liste des applications du cluster ; sa fiche donne le lien vers le cluster, ses applications et les autres membres. La ligne du cluster reste dans l'arbre si elle contient des applications (conteneurs), qui s'affichent dessous ; un simple groupe sans application (ex. `wazuh-paris`) n'y apparaît pas. |

### Le fichier vlans.csv

Une ligne par VLAN et par site : `site`, `vlan` (numéro), `nom`, `reseau` (ex. `10.10.30.0/24`), `passerelle`, `dhcp`, `usage`. Un clic sur un site affiche la liste de ses VLAN.

**Plan d'adressage (10.0.0.0/8)** : un site = un /16, un VLAN = un /24 dont le troisième octet est le numéro du VLAN, passerelle en `.1` sur le pare-feu actif du site (le FortiGate ; le Stormshield de secours s'il tombe). Exception : le VLAN 2 « Transit Cloud Connect » est découpé en petits réseaux point à point (/30) vers les liens OVHcloud Connect.

| Site | Plage | Exemples |
|---|---|---|
| Paris | `10.10.0.0/16` | VLAN 20 Identité = `10.10.20.0/24` ; VLAN 100 à 106 = utilisateurs de chaque service ; VLAN 110 à 116 = VDI de chaque service |
| Genève | `10.20.0.0/16` | VLAN 100 = tous les utilisateurs de Genève |
| OVH Site 1 | `10.30.0.0/16` | VLAN 20 = pilot light toujours allumé ; 30 DMZ ; 40 site web ; 50 plateforme SaaS |
| OVH Site 2 | `10.40.0.0/16` | Secours du site web et de la plateforme SaaS |

Les **réseaux de bascule** d'OVH Site 1 (« … (bascule) » dans vlans.csv) reprennent les plages de Paris : les machines recréées chez OVH gardent l'adresse du serveur tombé. Ils ne sont créés que si Paris est entièrement hors service. La colonne `vlan` d'infra.csv est remplie ; la colonne `ip` reste à remplir. Les adresses données en exemple dans ce README ne servent qu'à montrer le format.

Les totaux d'un site (sous son nom, et au clic) comptent tous les **serveurs** : VM, clusters Kubernetes, serveurs physiques et hyperviseurs. Les ressources additionnent les VM, les clusters et les serveurs physiques ; celles des hyperviseurs sont affichées à part (« Capacité des hyperviseurs ») car elles sont déjà utilisées par leurs VM. Les conteneurs, groupes et services managés ne sont pas comptés.

**Un cluster Kubernetes se traite comme une VM** : sa ligne porte directement les ressources de tous ses nœuds (vCPU, RAM, stockage additionnés), leurs adresses dans la colonne `ip` (`API : 10.10.31.20 | nœud1: 10.10.31.21 | …`), et le détail par nœud dans `justif_ressources`. Les conteneurs ont pour `parent` l'`id` du cluster. Pas de ligne VM entre le cluster et ses conteneurs.

**Exception : un cluster dont les VM tournent sur des hyperviseurs différents** (ex. K3s commun). Sa ligne `cluster` garde les conteneurs (affichés sous elle dans l'arbre) mais **n'a pas de ressources** ; chaque VM a sa propre ligne, rangée sous son hyperviseur (`parent` = `hyperviseur-infra-1`…). La page ne compte pas un cluster sans ressources, pour éviter un double comptage.

**Rangement par hyperviseur** : chaque VM du cluster Proxmox a pour `parent` son nœud préféré (`hyperviseur-infra-1` à `4`). C'est la répartition en temps normal : la haute disponibilité peut la déplacer après une panne.

**Ajouter un serveur** : ajoutez une ligne. **Ajouter un site** (une future filiale) : écrivez simplement son nom dans la colonne `site`, il apparaît automatiquement.

### Le fichier reseau.csv

Une ligne par équipement réseau (ou par groupe d'équipements identiques). Séparateur point-virgule, UTF-8.

| Colonne | Contenu |
|---|---|
| `id` | Identifiant court et unique (ex. `sw-dev`). |
| `site` | Site : `Paris`, `Genève`… |
| `zone` | Où il se trouve (salle serveur, service, local technique…). |
| `nom` | Nom affiché. |
| `modele` | Référence du matériel. |
| `categorie` | Pare-feu, switch de cœur, switch d'accès, borne Wi-Fi, imprimante… |
| `quantite` | Nombre d'équipements. |
| `liaisons` | À quoi il est relié et à quel débit. |
| `vlans` | VLAN qu'il transporte ou dans lequel il se trouve. |
| `commentaire` | Ce qu'il fait. |

Le **schéma réseau** (`reseau-shema.drawio.svg`) s'ouvre et se modifie dans draw.io comme le schéma d'architecture.

### Le schéma (infra-shema.drawio.svg)

Le schéma est enregistré en **SVG modifiable** : une image que la page affiche directement, mais qui contient aussi le schéma draw.io complet. Vous pouvez donc continuer à le modifier dans draw.io.

**Créer le fichier** (une seule fois) :

1. Ouvrez votre schéma dans draw.io (application ou app.diagrams.net).
2. **Fichier > Exporter en > SVG**.
3. Cochez **Inclure une copie de mon diagramme** (c'est ce qui le rend modifiable), puis **Exporter**.
4. Nommez le fichier exactement `infra-shema.drawio.svg` et déposez-le dans le dépôt, à côté de `index.html`.

**Le modifier ensuite** : ouvrez directement `infra-shema.drawio.svg` dans draw.io (**Fichier > Ouvrir**), modifiez, enregistrez (**Ctrl+S**) : draw.io réécrit le même fichier SVG. Déposez-le à nouveau sur GitHub. Plus besoin de garder un `.drawio` à part.

L'onglet **Schéma** propose zoom (−, +, 100 %, Ajuster) et un bouton de téléchargement. Il fonctionne aussi quand `index.html` est ouvert par un double-clic, sans Internet.

Ordre de recherche de la page : `infra-shema.drawio.svg`, puis `infra-shema.drawio.png` (PNG modifiable, même principe), puis `infra-shema.drawio` (affiché avec le visualiseur en ligne de diagrams.net, qui demande Internet). Si le fichier est vide, la page l'indique.

### Le fichier postes.csv

Une ligne par agent ou logiciel. Séparateur point-virgule, UTF-8.

| Colonne | Contenu |
|---|---|
| `id` | Identifiant court et unique (ex. `vdi-fortiedr`). |
| `cible` | `Poste d'accès` (portables de Paris et clients légers de Genève), `Session VDI`, ou les deux séparés par `\|`. Sert aux filtres. |
| `categorie` | Rubrique d'affichage (Système, Sécurité, Applications…). Les rubriques s'affichent dans l'ordre du fichier. |
| `nom` | Nom affiché. |
| `statut` | `Installé`, `Pilote uniquement`, `Option`, `À préciser`, `Web`, `Retiré` ou `Non installé`. Chaque statut a sa couleur ; `Web` alimente le filtre « Applications web » et `Retiré` le filtre « Retirés de Windows ». Pour une application web, `installation` indique où y accéder et `configuration` comment on s'y connecte. |
| `role` | À quoi ça sert (pour un logiciel retiré : ce que c'est). |
| `technologie` | Logiciel retenu et pourquoi (pour un logiciel retiré : par quoi il est remplacé). |
| `installation` | Comment il est installé : WAPT sur les PC, image maître des clients légers, modèle VDI (pour un logiciel retiré : comment il est retiré). |
| `configuration` | Comment il est configuré (GPO, Ansible, console…). |
| `mises_a_jour` | Comment il est mis à jour. |
| `serveur` | `id` du ou des serveurs de `infra.csv` concernés, séparés par `\|`. La fiche affiche un lien qui ouvre ce serveur dans l'onglet Inventaire. |
| `licence` | Licence ou coût. |
| `note` | Remarque libre. Pour un logiciel retiré ou non installé, c'est la raison affichée en tête de fiche. |

### Le fichier physiques.csv

Une ligne par serveur ou équipement physique. Séparateur point-virgule, UTF-8. L'onglet regroupe les machines par site, avec un résumé par site (nombre de serveurs, threads, RAM et stockage utile additionnés).

| Colonne | Contenu |
|---|---|
| `id` | Identifiant court et unique (ex. `phy-infra1`). |
| `site` | Site physique : `Paris`, `Genève`… Un nouveau site apparaît automatiquement, avec son filtre. |
| `emplacement` | Où se trouve la machine (salle serveur, local technique, baie…). |
| `nom` | Nom affiché. |
| `modele` | Référence du matériel (ex. `Lenovo ThinkSystem SR655 V3`). Vide si elle n'est pas encore choisie. |
| `categorie` | Rôle : hyperviseur d'infrastructure, hyperviseur VDI, serveur de sauvegarde, pare-feu… |
| `cluster` | Cluster dont la machine fait partie (ex. « Cluster Proxmox principal (nœud VDI) »), ou `Aucun`. |
| `processeur` | Processeurs (ex. `2 × 16 cœurs`). |
| `threads` | Nombre de threads (nombre). Vide pour un équipement réseau : il est alors compté comme équipement et non comme serveur. |
| `ram` | RAM en Go (nombre). |
| `stockage_detail` | Disques (ex. `2 × SSD 480 Go en miroir + 6 × NVMe 7,68 To`). |
| `stockage_utile` | Stockage utile en Go (nombre). |
| `reseau` | Cartes et liens réseau. |
| `inventaire` | `id` de la même machine dans `infra.csv`. La fiche affiche alors ce qui tourne dessus et un lien vers l'onglet Inventaire. |
| `justif_config` | Pourquoi ce modèle et cette configuration (besoin calculé, choix du processeur, de la mémoire, des disques). Affiché en tête de fiche. |
| `inclus` | Ce qui est livré avec le serveur de base. Éléments séparés par ` · ` ; dans chaque élément, ` — ` sépare l'élément de ce qu'il apporte. |
| `composants` | Ce qu'il faut commander en plus du serveur de base, même format : `Composant — pourquoi il est ajouté · Composant — pourquoi…`. |
| `commentaire` | Ce que fait la machine. Affiché en tête de fiche et sous le nom dans la liste. |

### Le fichier adressage.csv

Une ligne par adresse fixe, adresse virtuelle, plage DHCP ou réseau point à point. Séparateur point-virgule, UTF-8. Les réseaux eux-mêmes (un par VLAN) restent dans `vlans.csv` : l'onglet Adressage IP calcule leur masque et leur nombre d'adresses. La colonne `dhcp` de `vlans.csv` indique la plage automatique de chaque VLAN.

| Colonne | Contenu |
|---|---|
| `site` | `Paris`, `Genève`, `OVH Site 1`, `OVH Site 2` ou `Interconnexions` (tunnels IPsec, adresses de contrôle du SD-WAN). |
| `vlan` | Numéro du VLAN, ou `—` hors VLAN (VPN, adresses publiques, tunnels). |
| `adresse` | Une adresse (`10.10.21.12`), une plage (`10.10.100.50 – 10.10.100.250`) ou un petit réseau (`10.10.2.0/30`). |
| `masque` | Masque du réseau, en clair et en notation courte (`255.255.255.0 (/24)`). |
| `type` | Passerelle, IP fixe, IP d'administration, Adresse virtuelle, Réservation DHCP, Plage DHCP, Lien point à point, Pool VPN, Adresse publique, Plage réservée, IP fixe (bascule). |
| `categorie` | Serveurs, Réseau et sécurité, Énergie, Imprimantes, Postes, Sessions VDI, Téléphones, Wi-Fi, Interconnexions. Sert au filtre et au comptage en haut de l'onglet. |
| `equipement` | Ce qui porte l'adresse. |
| `inventaire` | `id` de la machine dans `infra.csv` : le nom devient un lien vers sa fiche. |
| `nombre` | Nombre d'appareils prévus (1 pour une adresse fixe). |
| `capacite` | Nombre d'adresses disponibles dans la plage. |
| `usage` | À quoi sert précisément l'adresse. |

La colonne `ip` de `infra.csv` reprend les adresses de chaque machine (plusieurs adresses séparées par ` | `, avec leur rôle : `Administration: 10.10.10.11 | Ceph: 10.10.12.11`).

### Le fichier equipements.csv

Une ligne par article (ou groupe d'articles identiques). Séparateur point-virgule, UTF-8. Prix **hors taxes, en euros** ; les nombres décimaux s'écrivent avec une virgule (ex. `19,99`).

| Colonne | Contenu |
|---|---|
| `id` | Identifiant court et unique (ex. `sw-coeur`). |
| `nature` | `Achat` (payé une fois) ou `Abonnement` (payé chaque mois ou chaque année). Détermine le tableau où la ligne apparaît. |
| `site` | `Paris`, `Genève`, `OVH Site 1`, `OVH Site 1 et 2`, ou `Commun` pour une licence qui sert à tous les sites. |
| `emplacement` | Où se trouve l'article (salle serveur, baie d'étage, bureau de chaque utilisateur…). |
| `type` | Serveur, FortiGate, Stormshield, Switch, Borne Wi-Fi, Câble, Baie, Onduleur / PDU, Imprimante, Téléphone fixe, Téléphone portable, Client léger, Licence, Cloud, Forfait mobile… Sert au filtre « Type ». |
| `designation` | Nom affiché. |
| `reference` | Marque, modèle, référence constructeur. |
| `quantite` | Nombre. |
| `prix_unitaire` | Prix d'une unité. Pour un abonnement : prix par mois ou par an selon `periodicite`. |
| `periodicite` | `Unique` pour un achat, `Mensuel` ou `Annuel` pour un abonnement. |
| `total` | `quantite × prix_unitaire`. Si vous le laissez vide, la page le calcule. |
| `cout_annuel` | Pour un abonnement : coût sur un an (× 12 si mensuel). Si vous le laissez vide, la page le calcule. |
| `relie_a` | À quoi l'article est branché ou rattaché. |
| `utilite` | À quoi il sert. |
| `source_prix` | `Prix constaté` (prix public ou revendeur relevé en 2026) ou `Estimation` (ordre de grandeur à faire confirmer par un devis), suivi d'une précision. Les estimations sont affichées en orange. |

### Enregistrer depuis Excel

Choisissez **Fichier > Enregistrer sous > CSV UTF-8 (délimité par des virgules)**. Excel français utilise le point-virgule, la page accepte les deux. Les fichiers enregistrés en CSV « classique » sont aussi lus, mais le format UTF-8 est le plus sûr pour les accents.

## Voir la page sur son ordinateur

Si vous ouvrez `index.html` par un double-clic, le navigateur interdit à la page de lire les fichiers toute seule. La page vous propose alors de **choisir les fichiers** (`infra.csv`, `vlans.csv`, `postes.csv`, `physiques.csv`, `reseau.csv`, `adressage.csv`, `equipements.csv`, `infra-shema.drawio.svg`, `reseau-shema.drawio.svg`), un par un ou tous ensemble, ou de les glisser sur la page. Elle reconnaît chaque fichier et l'affiche dans le bon onglet. Sur GitHub Pages, tout se charge automatiquement.

Autre solution en local : dans le dossier, lancez `python -m http.server`, puis ouvrez `http://localhost:8000`.

Le bouton **Ouvrir un fichier** permet aussi de prévisualiser une version modifiée avant de la déposer sur GitHub.
