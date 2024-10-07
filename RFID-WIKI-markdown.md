# RADIO IDENTIFICATION

La **Radio-Identification**, souvent nommée **RFID** (en anglais: Radio Frequency Identification), Permet de _mémoriser_ et _récupérer des données à distance_ via des _radio-étiquette_.

Les **radio-étiquette** sont des objets collés ou incorporés dans des _objets_, _produits_ et _êtres vivants_. celle-ci est équipé d'une **antenne** associé une _puce électronique_ qui reçoit et répond aux requêtes radio émises par l’émetteur-récepteur.

Ces _puces électroniques_ contient un identifiant et éventuellement des données complémentaires.

## Principe

Un système de **radio-identification** est composé de _deux entités_ qui _communiquent_ entre elles :
* un **marqueur**, nommé _radio-étiquette_, tag RFID, ou encore transpondeur, apposé sur l'élément à identifier et encodant des données numériques ; les données sont lues sans ligne de vue directe avec une _détection automatique_ et avec des _distances de lecture supérieures_ (de quelques cm (_NFC_) à 20 m selon le type de puces).
* d’un ou plusieurs **lecteurs RFID**, appelés aussi _interrogateurs_, _coupleurs_, ou _station de base_.

Le système est activé par un transfert d'énergie **électromagnétique**. Le lecteur agit généralement en maître, il envoie une onde **électromagnétique** en direction de l'objet à identifier. Il active ainsi le marqueur, qui lui renvoie de l'information.

Le lecteur envoie des _requêtes_ aux tags RFID pour récupérer des données stockées dans leur mémoire. Le tag, généralement télé-alimenté par le signal du lecteur, génère en premier lieu un code identifiant l’objet sur lequel il est déposé. La communication entre les deux entités s'engage. Le lecteur procède à une écriture d’information dans le tag.

### Fréquence
![Image des differente frequence utilisé par le RFID](https://upload.wikimedia.org/wikipedia/commons/thumb/2/29/Fr%C3%A9quencesPucesRFIDlamiotFr.jpg/550px-Fr%C3%A9quencesPucesRFIDlamiotFr.jpg)
***
Familles de fréquences	| Bandes de fréquences|	Régulations | Portée | Taux de transfert | Capacité de lecture près du métal ou des surfaces mouillées | Type de couplage| ISO/CEI 18000 | Applications typiques
---|---|---|---|---|---|---|---|---
LF | 120–150 kHz | Non régulé | 10 cm-50 cm | Lent | Le meilleur | Couplage inductif | ISO/CEI 18000-Partie 2 | Suivi des animaux, gestion des accès
HF | 13,56 MHz | Bande ISM | 10 cm–1 m | Lent à moyen | Moyen (Susceptibilité au métal) | Couplage inductif | ISO/CEI 18000-Partie 3 | Suivi des bagages, des livres dans les bibliothèques, surveillance électronique d’articles, porte-monnaie électronique, contrôle d’accès
UHF | 433 MHz | Appareils de courte portée | 1–100 m | Moyen à rapide | Mauvais  | Couplage électrique | ISO/CEI 18000-Partie 7 | Suivi dans la chaîne d’approvisionnement et gestion d’entrepôt, applications pour la défense
UHF | 865-868 MHz (Europe) 902-928 MHz (Amérique du Nord) | Bande ISM | 1–12 m | Rapide | Mauvais | Couplage électrique | ISO/CEI 18000-Partie 6 | Code-barres EAN, suivi de chemin de fer, système de télécommande
SHF | 2450-5 800 MH | Bande ISM | 1–2 m | Très rapide | Le pire | Couplage électrique | ISO/CEI 18000-Partie 4 | Télépéage, suivi de chemin de fer, 802.11 WLAN, standards Bluetooth
ULB | 3.1–10 GHz | ULB | Supérieur à 200 m | Très rapide | - | Couplage électrique | Non défini | -

## Application

Les différentes **apllication** du RFID sont le:
* Accès aux _Transport en commun_ avec comme exemple [la Metropole](https://www.lametropolemobilite.fr/) qui utilise des cartes pour pouvoir utilisé sont réseau
* **Guidage** des personnes. L’office de tourisme des Hautes Terres de Provence (Alpes-de-Haute-Provence) a créé des promenades où les familles vont de lieux en lieux, en glanant des indices que leur dévoilent de faux rochers, dans lesquels sont dissimulés des haut-parleurs, qui se mettent en marche lorsqu'une **puce** (collée sur un livret « magique ») en est approchée.
* **Circulation des personnes**. À l'université de Cornell, accès des étudiants à la bibliothèque à toute heure sans formalité. En France, la clinique de Montfermeil utilise des bracelets équipés de **puce RFID** pour prévenir l'enlèvement des nouveau-nés.
* **Bibliothéconomie**. Bibliothèque de Rennes Métropole au Champs Libres, bibliothèque de Cornell, bibliothèques des Pays-Bas (puce SLI de Philips). Identification de livres pour enfants par le Nabaztag pour téléchargement des livres audio correspondants.
* **Parcs de véhicules**. Vélos de Vélib' à Paris et de Vélo'v à Lyon, autopartage.
* **Épreuves sportives**. Marathon de Paris, semi-marathon Marseille-Cassis), Tour de France). Les puces sont fixées sur une chaussure, un cadre de vélo, ou le dossard des participants pour le chronométrage individuel lors du passage des lignes de départ et d’arrivée.

![carte de bus qui utilise rfid](https://www.rtm.fr/sites/default/files/styles/image_bloc_multiple_paragraphe/public/2019-04/lacarte.jpg?itok=yQBUcHff)

## Sources
* [Wikipedia](https://fr.wikipedia.org/wiki/Radio-identification)