# Cahier des charges  
## Véhicule chenillé miniature connecté avec suivi d’objet

**Version :** 1.0  
**Projet :** TFE  
**Durée estimée :** environ 450 heures  
**Porteur du projet :** Liam Gérard  
**Client :** Corentin Mertens  
**Rapporteur :**   
**Date :** 09 octobre 2026

---

## 1. Présentation du projet

### 1.1 Contexte

Le projet consiste à transformer un modèle réduit de véhicule chenillé initialement inerte en un prototype motorisé et connecté. Le véhicule sera équipé de moteurs (un par chenille), d’une tourelle orientable (également à l'aide d'un moteur) et d’une caméra permettant à un utilisateur de le piloter et d’observer son environnement à distance.

Le contrôle du véhicule sera réalisé depuis une application web. Celle-ci devra permettre de commander les déplacements, d’orienter la tourelle et de visualiser le flux vidéo transmis par la caméra embarquée.

Le projet intégrera également une fonctionnalité de traitement d’image. L’utilisateur pourra sélectionner manuellement un objet dans le flux vidéo. Le système devra ensuite analyser la position de cet objet et orienter automatiquement la tourelle afin de maintenir l’objet au centre de l’image.

Le projet mobilisera plusieurs domaines traités lors des nombreux cours de ce cursus:

- cours d'électronique : électronique et alimentation, programmation embarquée
- cours de traitement de signal : traitement de l'image, transmission du flux vidéo 
- cours de développement web : application et affichage du flux vidéo
- cours de réseaux : sécurisation du flux vidéo
- gestion de projet : documentation et l'organisation
  
### 1.2 Problématique

Comment concevoir et réaliser un véhicule chenillé miniature capable d’être piloté à distance depuis une application, de transmettre un flux vidéo en direct et de maintenir automatiquement un objet sélectionné au centre de l’image grâce au traitement d’image ?

### 1.3 Finalité

La finalité du projet est de produire un prototype fonctionnel, démontrable et documenté, permettant de valider l’intégration entre :

- un système mécanique motorisé 
- une architecture électronique 
- un système embarqué 
- une application de contrôle 
- un flux vidéo 
- un algorithme de suivi d’objet


---

## 2. Objectifs du projet

### 2.1 Objectif général

Concevoir et réaliser un véhicule chenillé miniature connecté, pilotable depuis une application, équipé d’une caméra orientable et capable de suivre automatiquement un objet sélectionné dans son flux vidéo.

### 2.2 Objectifs spécifiques

Le projet devra permettre de :

- motoriser un modèle réduit de véhicule chenillé 
- contrôler séparément les deux chenilles 
- assurer les déplacements vers l’avant et l’arrière 
- réaliser des rotations sur place 
- motoriser l’orientation horizontale de la tourelle 
- intégrer une caméra dans la tourelle 
- transmettre un flux vidéo vers une application 
- développer une interface de commande simple et intuitive 
- assurer la communication entre l’application, le véhicule et ses différents composants 
- permettre à l’utilisateur de sélectionner manuellement un objet dans l’image 
- suivre automatiquement la position de l’objet sélectionné 
- orienter la tourelle afin de conserver cet objet au centre de l’image 
- documenter et tester le fonctionnement du système

---

# 3. Liste des fonctionnalités attendues

Les fonctionnalités sont classées selon la méthode **MoSCoW** :

- **Must** : fonctionnalité indispensable à la réussite du projet ;
- **Should** : fonctionnalité importante, mais pouvant être reportée ;
- **Could** : fonctionnalité optionnelle réalisée si le temps le permet ;
- **Won’t** : fonctionnalité exclue du périmètre actuel.

---

## 3.1 Véhicule et électronique

| Priorité | Fonctionnalité |
|---|---|
| Must | Motoriser un modèle réduit de véhicule chenillé. |
| Must | Permettre le déplacement indépendant des deux chenilles. |
| Must | Permettre les déplacements vers l’avant et l’arrière. |
| Must | Permettre les rotations sur place. |
| Must | Concevoir un système d’alimentation adapté aux moteurs et aux composants électroniques. |
| Must | Prévoir un arrêt des moteurs en cas de perte de communication. |
| Should | Mesurer la consommation électrique du véhicule. |
| Should | Ajouter des encodeurs afin d’obtenir des informations sur la rotation des moteurs. |


## 3.2 Tourelle et caméra

| Priorité | Fonctionnalité |
|---|---|
| Must | Motoriser l’orientation horizontale de la tourelle. |
| Must | Intégrer une caméra dans la tourelle. |
| Must | Permettre la commande manuelle de la tourelle. |
| Must | Orienter automatiquement la tourelle pendant le suivi d’objet. |
| Should | Prévoir des limites de rotation afin de protéger les câbles et les composants. |


---

## 3.3 Application et interface de commande

| Priorité | Fonctionnalité |
|---|---|
| Must | Développer une application de contrôle. |
| Must | Afficher une interface de déplacement du véhicule. |
| Must | Afficher une interface de commande de la tourelle. |
| Must | Afficher le flux vidéo de la caméra. |
| Must | Afficher l’état de la connexion. |
| Must | Permettre l’activation et l’arrêt du suivi d’objet. |
| Must | Prévoir un bouton d’arrêt facilement accessible. |
| Should | Afficher le niveau de batterie. |
| Should | Ajouter un mode de commande manuel et un mode de suivi. |
| Could | Ajouter la compatibilité avec une manette Bluetooth. |


---

## 3.4 Communication et transmission vidéo

| Priorité | Fonctionnalité |
|---|---|
| Must | Assurer la communication entre l’application et le véhicule. |
| Must | Assurer la communication entre l’ordinateur embarqué et le microcontrôleur. |
| Must | Transmettre le flux vidéo vers l’application. |
| Must | Définir et documenter un protocole de communication. |
| Must | Vérifier les commandes reçues avant leur exécution. |
| Must | Détecter une perte de communication. |
| Must | Arrêter les moteurs en cas de perte de communication. |
| Should | Ajouter une authentification. |
| Should | Sécuriser les échanges réseau. |
| Should | Journaliser les erreurs et les événements importants. |
| Could | Utiliser WebRTC afin de réduire la latence vidéo. |

### Objectifs indicatifs

| Paramètre | Objectif |
|---|---:|
| Résolution minimale | 640 × 480 pixels |
| Fréquence vidéo souhaitée | 15 images par seconde ou plus |
| Latence de commande souhaitée | Moins de 300 ms |
| Réaction à une perte de communication | Moins de 2 secondes |
| Fonctionnement simultané | Commande et vidéo disponibles ensemble |

Ces valeurs seront mesurées et pourront être ajustées selon le matériel choisi.

---

## 3.5 Traitement d’image et suivi d’objet

| Priorité | Fonctionnalité |
|---|---|
| Must | Permettre à l’utilisateur de sélectionner manuellement un objet dans l’image. |
| Must | Afficher la zone sélectionnée. |
| Must | Suivre la position de l’objet dans le flux vidéo. |
| Must | Afficher la zone suivie sur la vidéo. |
| Must | Détecter une perte probable de l’objet. |
| Must | Orienter la tourelle afin de conserver l’objet proche du centre de l’image. |
| Must | Permettre l’arrêt manuel du suivi. |
| Should | Lisser la position de l’objet afin de limiter les mouvements brusques. |
| Should | Comparer plusieurs algorithmes de suivi. |
| Could | Réacquérir automatiquement l’objet après une perte temporaire. |
| Could | Détecter automatiquement certaines catégories d’objets. |
| Could | Suivre plusieurs objets. |

---

## 3.6 Documentation, sécurité et maintenance

| Priorité | Fonctionnalité |
|---|---|
| Must | Documenter l’architecture matérielle et logicielle. |
| Must | Documenter le protocole de communication. |
| Must | Organiser le code dans une structure claire. |
| Must | Documenter les tests et les résultats obtenus. |
| Must | Prendre en compte la sécurité électrique et logicielle. |
| Must | Prévoir une démonstration du prototype. |
| Should | Vérifier la compatibilité avec plusieurs appareils ou navigateurs. |
| Should | Ajouter une authentification. |
| Could | Ajouter une page de statistiques d’utilisation. |

---

## 3.7 Fonctionnalités décoratives

| Priorité | Fonctionnalité |
|---|---|
| Could | Ajouter un système sonore. |
| Could | Ajouter un effet de fumée décoratif. |

### Son

Le système sonore pourrait reproduire :

- un bruit de moteur ;
- un son de démarrage ;
- un signal d’avertissement ;
- un son indiquant la perte de connexion.

Le son devra pouvoir être désactivé et ne devra pas empêcher le fonctionnement principal du véhicule.

### Fumée

L’effet de fumée sera uniquement décoratif. Il devra :

- utiliser un système basse température ;
- être isolé des composants électroniques ;
- disposer d’un arrêt indépendant ;
- être protégé contre les fuites ;

Cette fonctionnalité pourra être supprimée si elle présente un risque pour le matériel, l’utilisateur ou l’autonomie.

---