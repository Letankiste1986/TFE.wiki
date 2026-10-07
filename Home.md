# Cahier des charges  
## Véhicule chenillé miniature connecté avec suivi d’objet

**Version :** 1.0  
**Projet :** TFE  
**Durée estimée :** environ 450 heures  
**Porteur du projet :** Liam Gérard  
**Client :** Corentin Mertens
**Rapporteur :** [Nom du professeur]  
**Date :** 09 octobre 2026

---

## 1. Présentation du projet

### 1.1 Contexte

Le projet consiste à transformer un modèle réduit de véhicule chenillé initialement inerte en un prototype motorisé et connecté. Le véhicule sera équipé de moteurs (un par chenille), d’une tourelle orientable (également à l'aide d'un moteur) et d’une caméra permettant à un utilisateur de le piloter et d’observer son environnement à distance.

Le contrôle du véhicule sera réalisé depuis une application web. Celle-ci devra permettre de commander les déplacements, d’orienter la tourelle et de visualiser le flux vidéo transmis par la caméra embarquée.

Le projet intégrera également une fonctionnalité de traitement d’image. L’utilisateur pourra sélectionner manuellement un objet dans le flux vidéo. Le système devra ensuite analyser la position de cet objet et orienter automatiquement la tourelle afin de maintenir l’objet au centre de l’image.

Le projet mobilisera plusieurs domaines traités lors des nombreux cours de ce cursus:

- électronique et alimentation => cours d'électronique/électricité
- programmation embarquée => cours d'électronique
- communication réseau => cours de réseau/admin
- développement web => cours de développement
- transmission vidéo => traitement de signal
- traitement d’image => cours de traitement d'image
- commande de moteurs => cours d'électronique
- tests et documentation => vu lors de ce cursus dans le cadre des nombreux projets à effectuer

### 1.2 Problématique

Comment concevoir et réaliser un véhicule chenillé miniature capable d’être piloté à distance depuis une application, de transmettre un flux vidéo en direct et de maintenir automatiquement un objet sélectionné au centre de l’image grâce au traitement d’image ?

### 1.3 Finalité

La finalité du projet est de produire un prototype fonctionnel, démontrable et documenté, permettant de valider l’intégration entre :

- un système mécanique motorisé ;
- une architecture électronique ;
- un système embarqué ;
- une application de contrôle ;
- un flux vidéo ;
- un algorithme de suivi d’objet.

Le projet aura une vocation expérimentale et pédagogique. Il ne s’agit pas de reproduire un système militaire réel, mais de réaliser une plateforme miniature d’observation et de contrôle à distance.

---

## 2. Objectifs du projet

### 2.1 Objectif général

Concevoir et réaliser un véhicule chenillé miniature connecté, pilotable depuis une application, équipé d’une caméra orientable et capable de suivre automatiquement un objet sélectionné dans son flux vidéo.

### 2.2 Objectifs spécifiques

Le projet devra permettre de :

- motoriser un modèle réduit de véhicule chenillé ;
- contrôler séparément les deux chenilles ;
- assurer les déplacements vers l’avant et l’arrière ;
- réaliser des rotations sur place ;
- motoriser l’orientation horizontale de la tourelle ;
- intégrer une caméra dans la tourelle ;
- transmettre un flux vidéo vers une application ;
- développer une interface de commande simple et intuitive ;
- assurer la communication entre l’application, le véhicule et ses différents composants ;
- permettre à l’utilisateur de sélectionner manuellement un objet dans l’image ;
- suivre automatiquement la position de l’objet sélectionné ;
- orienter la tourelle afin de conserver cet objet au centre de l’image ;
- documenter et tester le fonctionnement du système.

---

## 3. Périmètre fonctionnel

Le projet est divisé en fonctionnalités obligatoires et secondaires. Les fonctionnalités obligatoires constituent le périmètre minimal de réussite du TFE. Les fonctionnalités secondaires pourront être ajoutées si le temps disponible et la stabilité du prototype le permettent.

### 3.1 Fonctionnalités obligatoires

#### F01 – Motorisation du véhicule

Le modèle réduit devra être transformé en véhicule motorisé. La motorisation devra être suffisamment puissante pour déplacer le véhicule sur une surface de test adaptée.

**Critères d’acceptation :**

- le véhicule peut démarrer et s’arrêter de manière contrôlée ;
- les moteurs sont fixés correctement ;
- les composants électriques sont protégés ;
- le véhicule peut se déplacer sans alimentation externe fixe.

#### F02 – Commande indépendante des chenilles

Les deux chenilles devront être commandées indépendamment afin de permettre :

- le déplacement vers l’avant ;
- le déplacement vers l’arrière ;
- les virages ;
- la rotation sur place.

**Critères d’acceptation :**

- chaque chenille peut recevoir une consigne de vitesse et de direction ;
- le véhicule peut tourner à gauche et à droite ;
- le véhicule peut effectuer une rotation sur place ;
- les commandes sont transmises sans inversion imprévue.

#### F03 – Système d’alimentation

Un système d’alimentation adapté devra être conçu pour les moteurs, les servomoteurs, la caméra et les composants informatiques.

Le système devra tenir compte :

- de la tension nécessaire à chaque composant ;
- du courant consommé en fonctionnement normal ;
- des pointes de courant au démarrage ;
- de l’autonomie ;
- de la protection contre les courts-circuits ;
- de la séparation entre puissance moteur et logique électronique.

**Critères d’acceptation :**

- les composants reçoivent une tension appropriée ;
- aucun redémarrage intempestif n’est provoqué par les moteurs ;
- la batterie est protégée par un interrupteur et un fusible adaptés ;
- l’autonomie est mesurée et documentée.

#### F04 – Orientation de la tourelle

La tourelle devra pouvoir être orientée horizontalement au moyen d’un moteur ou d’un servomoteur.

**Critères d’acceptation :**

- l’utilisateur peut orienter la tourelle depuis l’application ;
- la tourelle s’arrête lorsque la commande s’arrête ;
- des limites mécaniques ou logicielles évitent d’endommager les câbles ;
- la tourelle reste stable pendant le fonctionnement.

#### F05 – Intégration de la caméra

Une caméra devra être installée dans la tourelle. Elle devra fournir une image exploitable pour l’utilisateur et pour le traitement d’image.

**Critères d’acceptation :**

- la caméra est fixée solidement ;
- l’image est suffisamment nette pour sélectionner un objet ;
- la caméra suit l’orientation de la tourelle ;
- l’image peut être consultée depuis l’application.

#### F06 – Transmission vidéo

Le flux vidéo de la caméra devra être transmis vers l’application à travers le réseau.

Les paramètres suivants devront être étudiés :

- résolution ;
- fréquence d’image ;
- latence ;
- stabilité ;
- consommation de bande passante.

**Critères d’acceptation :**

- l’application affiche le flux vidéo ;
- le flux reste exploitable pendant les déplacements ;
- la latence est mesurée ;
- un message d’erreur est affiché en cas de perte du flux.

La solution technique pourra utiliser un flux MJPEG, H.264, RTSP ou WebRTC selon les contraintes du matériel et de l’application.

#### F07 – Application de commande

Une application devra permettre à l’utilisateur de contrôler le véhicule et de visualiser les images de la caméra.

L’interface devra au minimum contenir :

- une commande de déplacement ;
- une commande d’orientation de la tourelle ;
- la visualisation du flux vidéo ;
- un indicateur de connexion ;
- un bouton d’arrêt ;
- l’état du mode de fonctionnement.

**Critères d’acceptation :**

- l’interface est compréhensible sans explication détaillée ;
- les commandes sont accessibles rapidement ;
- le bouton d’arrêt est clairement identifiable ;
- les erreurs réseau sont signalées à l’utilisateur ;
- l’application ne transmet pas de commandes incohérentes.

#### F08 – Communication entre les composants

Le système devra assurer la communication entre :

- l’application ;
- l’ordinateur ou contrôleur embarqué ;
- le microcontrôleur ;
- les moteurs ;
- la tourelle ;
- la caméra ;
- les éventuels capteurs.

Un protocole de communication documenté devra être défini. Il pourra utiliser, selon l’architecture choisie :

- WebSocket ;
- HTTP ;
- MQTT ;
- UART ;
- I2C ;
- PWM ;
- un format de messages JSON.

**Critères d’acceptation :**

- les commandes sont correctement interprétées ;
- les messages invalides sont rejetés ;
- le système détecte une perte de communication ;
- l’état de connexion est visible dans l’application ;
- les messages importants peuvent être journalisés.

#### F09 – Sélection manuelle d’un objet

L’utilisateur devra pouvoir sélectionner un objet dans le flux vidéo, par exemple en dessinant une zone rectangulaire autour de celui-ci.

**Critères d’acceptation :**

- l’utilisateur peut sélectionner une zone visible ;
- la zone sélectionnée est affichée ;
- la sélection peut être annulée ;
- un message informe l’utilisateur du démarrage du suivi ;
- une nouvelle sélection peut remplacer l’ancienne.

#### F10 – Suivi automatique de l’objet

Le système devra suivre la position de l’objet sélectionné dans les images successives.

Un algorithme de suivi d’objet basé sur OpenCV pourra être utilisé, par exemple CSRT, KCF ou MOSSE.

**Critères d’acceptation :**

- la position de l’objet est mise à jour au cours du temps ;
- la zone suivie est affichée sur le flux vidéo ;
- le système indique si le suivi est actif ;
- le système détecte une perte probable de l’objet ;
- l’utilisateur peut arrêter manuellement le suivi.

#### F11 – Orientation automatique de la tourelle

La tourelle devra être orientée automatiquement en fonction de la position de l’objet dans l’image.

Le système devra comparer :

- le centre de l’image ;
- le centre de la zone suivie.

L’écart horizontal permettra de déterminer le sens de rotation de la tourelle. Une zone morte devra être prévue afin d’éviter les oscillations lorsque l’objet est proche du centre.

**Critères d’acceptation :**

- la tourelle tourne du côté correspondant à la position de l’objet ;
- la tourelle ralentit lorsque l’objet approche du centre ;
- la tourelle s’arrête lorsque l’objet est suffisamment centré ;
- les limites mécaniques sont respectées ;
- la tourelle s’arrête si l’objet est perdu.

### 3.2 Fonctionnalités secondaires

Les fonctionnalités suivantes ne seront réalisées qu’après validation complète des fonctionnalités obligatoires.

#### S01 – Son

Ajouter un système sonore permettant de reproduire un bruit de moteur, un son de démarrage ou un signal d’état.

Le système pourrait comprendre :

- un haut-parleur ;
- un amplificateur ;
- un module audio ;
- des fichiers sonores stockés localement ;
- une commande depuis l’application.

Le son devra rester désactivable et ne devra pas empêcher le fonctionnement principal du véhicule.

#### S02 – Effet de fumée

Ajouter un effet visuel de fumée à vocation décorative et démonstrative.

Cette fonctionnalité devra utiliser un système basse température et adapté à une utilisation miniature. Elle devra être isolée des composants électroniques et ne devra pas produire de flamme, de chaleur excessive ou de liquide susceptible d’endommager le véhicule.

**Conditions :**

- utilisation uniquement dans un environnement contrôlé ;
- réservoir et alimentation séparés ;
- protection contre les fuites ;
- arrêt indépendant ;
- validation par l’encadrant avant intégration.

La fumée est une fonctionnalité esthétique et ne doit pas être présentée comme un dispositif opérationnel. Elle pourra être supprimée si elle compromet la sécurité, l’autonomie ou la fiabilité du prototype.

#### S03 – Télémétrie

Afficher dans l’application :

- le niveau de batterie ;
- la température de l’électronique ;
- l’état de la connexion ;
- le mode actuel ;
- l’état du suivi ;
- la durée de fonctionnement.

#### S04 – Sécurité réseau

Ajouter une authentification et une communication sécurisée.

#### S05 – Orientation verticale de la caméra

Ajouter un second axe motorisé permettant d’incliner la caméra verticalement. Cette fonctionnalité est intéressante, mais elle pourra être exclue du périmètre principal afin de limiter les risques mécaniques.

#### S06 – Enregistrement vidéo

Permettre l’enregistrement d’images ou de séquences vidéo pour analyser les performances du suivi et documenter les essais.

---

## 4. Fonctionnalités exclues

Les éléments suivants ne font pas partie du périmètre prévu :

- système de tir ou de lancement de projectile ;
- usage offensif ou militaire ;
- conduite autonome complète ;
- reconnaissance faciale ;
- surveillance de personnes ;
- contrôle public sur Internet sans sécurisation ;
- cartographie avancée ;
- reconnaissance universelle de tous les objets ;
- suivi garanti en cas d’occultation complète de l’objet.

Le système est conçu comme un prototype pédagogique de robotique et d’observation.

---

## 5. Architecture envisagée

### 5.1 Architecture générale

```text
Application mobile
        │
        │ Wi-Fi / WebSocket / flux vidéo
        │
Ordinateur embarqué
        ├── serveur de communication
        ├── traitement vidéo
        ├── suivi d’objet
        └── logique de commande
                │
                │ UART, Wi-Fi ou USB
                │
Microcontrôleur
        ├── commande des moteurs
        ├── commande de la tourelle
        ├── lecture des capteurs
        └── arrêt de sécurité
```

### 5.2 Composants envisagés

- châssis chenillé miniature ;
- deux moteurs à courant continu avec réducteurs ;
- contrôleur double moteur ;
- microcontrôleur, par exemple ESP32 ;
- Raspberry Pi ou ordinateur embarqué équivalent ;
- caméra compatible ;
- servomoteur ou moteur pour la tourelle ;
- batterie rechargeable ;
- convertisseurs de tension ;
- capteur de tension ;
- bouton d’arrêt d’urgence ;
- fusible ;
- boîtier de protection ;
- haut-parleur et module audio en option ;
- module de fumée basse température en option.

Le choix définitif des composants dépendra des essais de courant, de la masse du véhicule, de la puissance nécessaire et du budget disponible.

---

## 6. Contraintes techniques

### 6.1 Contraintes fonctionnelles

- Le véhicule doit pouvoir être piloté par une seule personne.
- Les commandes doivent être compréhensibles.
- Le système doit fonctionner sur une surface de test définie.
- L’application doit signaler les erreurs importantes.
- Le suivi automatique doit pouvoir être désactivé.
- Le système doit s’arrêter en cas de perte de communication.

### 6.2 Contraintes de sécurité

- Un bouton d’arrêt physique doit être présent.
- Les moteurs doivent être arrêtés en cas de perte de connexion.
- Les commandes reçues doivent être vérifiées.
- Les valeurs de vitesse et d’angle doivent être limitées.
- Le véhicule ne doit pas démarrer automatiquement après un redémarrage.
- Les câbles doivent être protégés contre l’arrachement et les parties mobiles.
- La batterie doit être protégée contre les courts-circuits.
- Le système de fumée optionnel doit être isolé et désactivable.

### 6.3 Contraintes de performance

Les valeurs définitives seront définies après les premiers essais. Les objectifs indicatifs sont :

| Paramètre | Objectif indicatif |
|---|---:|
| Résolution vidéo minimale | 640 × 480 pixels |
| Fréquence vidéo souhaitée | 15 images/s ou plus |
| Latence de commande souhaitée | inférieure à 300 ms |
| Temps de réaction à une perte de connexion | inférieur à 2 s |
| Durée de fonctionnement | à mesurer et documenter |
| Nombre d’objets suivis | 1 objet |
| Mode de suivi | sélection manuelle |
| Zone de centrage | définie autour du centre de l’image |

Ces valeurs pourront être ajustées en fonction du matériel et devront être justifiées dans le rapport.

---

## 7. Scénarios d’utilisation

### Scénario 1 – Démarrage

1. L’utilisateur met le véhicule sous tension.
2. Le système démarre sans activer les moteurs.
3. L’application établit la connexion.
4. L’application affiche l’état du véhicule.
5. Le véhicule devient disponible pour le pilotage.

### Scénario 2 – Déplacement manuel

1. L’utilisateur ouvre l’écran de pilotage.
2. Il commande les deux chenilles.
3. Le véhicule avance, recule ou tourne.
4. L’utilisateur relâche la commande.
5. Le véhicule s’arrête.

### Scénario 3 – Orientation manuelle

1. L’utilisateur affiche le flux vidéo.
2. Il commande l’orientation horizontale de la tourelle.
3. La caméra se déplace dans la direction demandée.
4. La tourelle s’arrête lorsque la commande cesse.
5. Les limites de rotation sont respectées.

### Scénario 4 – Sélection d’un objet

1. L’utilisateur affiche le flux vidéo.
2. Il sélectionne un objet visible.
3. Une zone est dessinée autour de l’objet.
4. Le système initialise le tracker.
5. L’application indique que le suivi est actif.

### Scénario 5 – Suivi automatique

1. Le véhicule se déplace.
2. Le tracker met à jour la position de l’objet.
3. Le système calcule l’écart entre l’objet et le centre de l’image.
4. La tourelle tourne pour corriger cet écart.
5. La tourelle s’arrête lorsque l’objet est suffisamment centré.

### Scénario 6 – Perte de l’objet

1. L’objet est masqué ou sort du champ de vision.
2. Le tracker indique une perte ou une confiance insuffisante.
3. La tourelle arrête son mouvement automatique.
4. L’application affiche un avertissement.
5. L’utilisateur peut arrêter le suivi ou sélectionner un nouvel objet.

### Scénario 7 – Perte de communication

1. La connexion entre l’application et le véhicule est interrompue.
2. Le véhicule détecte l’absence de commandes.
3. Les moteurs sont arrêtés automatiquement.
4. La tourelle cesse son mouvement automatique.
5. L’application informe l’utilisateur de la perte de connexion.

---

## 8. Critères de réussite

Le projet sera considéré comme réussi si les conditions suivantes sont remplies.

### 8.1 Niveau obligatoire

- le véhicule se déplace de manière contrôlée ;
- les deux chenilles sont commandées indépendamment ;
- la tourelle peut être orientée horizontalement ;
- la caméra transmet un flux vidéo vers l’application ;
- l’application permet le contrôle du véhicule ;
- la communication entre les composants est fonctionnelle ;
- un objet peut être sélectionné manuellement ;
- l’objet sélectionné peut être suivi dans le flux vidéo ;
- la tourelle peut corriger sa position pour maintenir l’objet proche du centre ;
- le système s’arrête en cas de perte de communication ;
- l’ensemble est présenté avec une documentation technique.

### 8.2 Niveau secondaire

- le son est intégré ;
- l’effet de fumée est intégré en toute sécurité ;
- les données de télémétrie sont affichées ;
- la communication est authentifiée et chiffrée ;
- la caméra dispose d’un second axe vertical ;
- des séquences vidéo peuvent être enregistrées.

---

## 9. Méthode de validation

Les tests seront réalisés progressivement.

### 9.1 Tests électroniques

- vérification des tensions ;
- mesure du courant des moteurs ;
- test de chaque moteur indépendamment ;
- test des servomoteurs ;
- test de l’alimentation sous charge ;
- test du bouton d’arrêt.

### 9.2 Tests logiciels

- test de connexion ;
- test de transmission des commandes ;
- test de validation des messages ;
- test de reconnexion ;
- test de l’arrêt automatique ;
- test du traitement des erreurs.

### 9.3 Tests vidéo

- vérification de la résolution ;
- mesure de la fréquence d’image ;
- mesure de la latence ;
- test de stabilité ;
- test avec plusieurs conditions d’éclairage.

### 9.4 Tests de suivi

Le suivi sera testé avec :

- un objet immobile ;
- un objet se déplaçant lentement ;
- un déplacement du châssis ;
- différents arrière-plans ;
- plusieurs conditions d’éclairage ;
- une occultation partielle ;
- une perte complète de l’objet.

Les résultats pourront être évalués avec :

- taux de suivi réussi ;
- durée moyenne avant perte ;
- erreur moyenne par rapport au centre ;
- temps de réaction de la tourelle ;
- nombre d’oscillations ;
- fréquence des réinitialisations manuelles.

---

## 10. Livrables attendus

Les livrables du projet seront :

- le prototype physique du véhicule ;
- l’application de commande ;
- le code du système embarqué ;
- le code du traitement d’image ;
- le protocole de communication documenté ;
- les schémas électroniques ;
- le schéma d’architecture logicielle ;
- les fichiers de configuration ;
- le rapport de tests ;
- le manuel d’installation ;
- le manuel d’utilisation ;
- le cahier des charges finalisé ;
- le rapport de TFE ;
- une démonstration du prototype.

---

## 11. Planning indicatif

| Phase | Contenu | Durée |
|---|---|---:|
| Analyse | Recherche, besoins, contraintes, risques | 25 h |
| Cahier des charges | Spécifications, critères d’acceptation | 20 h |
| Conception | Architecture matérielle et logicielle | 35 h |
| Prototype électronique | Moteurs, alimentation, servos, capteurs | 55 h |
| Système embarqué | Commandes, sécurité, communication bas niveau | 55 h |
| Application | Interface, commandes, connexion, vidéo | 65 h |
| Vidéo | Capture, transmission et affichage | 30 h |
| Traitement d’image | Sélection, suivi, calcul de position | 45 h |
| Pilotage automatique | Correction de position de la tourelle | 30 h |
| Intégration mécanique | Fixation, câblage, boîtier, stabilité | 25 h |
| Tests | Fonctionnels, performance, sécurité | 35 h |
| Documentation | Rapport, manuels, schémas, présentation | 30 h |
| **Total indicatif** |  | **450 h** |

Les fonctionnalités secondaires, notamment le son et la fumée, seront développées uniquement après stabilisation des fonctionnalités obligatoires et si le planning le permet.

---

## 12. Risques et mesures préventives

| Risque | Impact | Mesure préventive |
|---|---|---|
| Moteurs trop faibles | Élevé | Mesurer le poids et le courant avant le choix définitif |
| Batterie insuffisante | Élevé | Séparer les alimentations et mesurer l’autonomie |
| Parasites électriques | Élevé | Utiliser des convertisseurs et condensateurs adaptés |
| Latence vidéo trop importante | Élevé | Commencer avec une résolution réduite et mesurer la latence |
| Suivi d’objet instable | Élevé | Commencer par un tracker avec sélection manuelle |
| Perte de connexion | Élevé | Ajouter un watchdog et un arrêt automatique |
| Vibrations de la caméra | Moyen | Utiliser un support rigide ou amorti |
| Surchauffe | Moyen | Ajouter un boîtier ventilé et mesurer les températures |
| Tourelle bloquée | Moyen | Ajouter des limites mécaniques et logicielles |
| Retard du projet | Élevé | Définir une version minimale sans les options |
| Fuite ou chaleur liée à la fumée | Élevé | Garder cette fonction optionnelle et isolée |

---

## 13. Limites du projet

Le suivi d’objet ne pourra pas être considéré comme infaillible. Il pourra perdre la cible dans les cas suivants :

- occultation complète ;
- changement important d’éclairage ;
- déplacement très rapide ;
- objet très similaire à l’arrière-plan ;
- sortie du champ de vision ;
- vibrations importantes ;
- latence excessive du flux vidéo.

Le système sera conçu pour suivre un seul objet sélectionné manuellement. La reconnaissance automatique de catégories d’objets et le suivi de plusieurs cibles ne font pas partie des fonctionnalités obligatoires.

La première version pourra fonctionner uniquement sur un réseau local. Un contrôle depuis Internet ne sera envisagé que si le temps restant permet d’ajouter une sécurité suffisante.

---

## 14. Conclusion

Ce projet vise à réaliser un prototype pluridisciplinaire combinant modélisme, électronique, robotique, développement logiciel et traitement d’image.

La réussite minimale repose sur la réalisation d’un véhicule chenillé motorisé, contrôlable depuis une application, équipé d’une caméra et capable de suivre un objet sélectionné manuellement. Les fonctionnalités de son, de fumée, de télémétrie avancée et de sécurisation renforcée seront ajoutées uniquement après validation du socle obligatoire.

Le projet sera évalué non seulement sur le fonctionnement du prototype, mais également sur la qualité de son architecture, la fiabilité de ses communications, la sécurité de son comportement, la précision des tests et la qualité de sa documentation.
