# Système de Gestion d'Hôtel — UML

## Présentation

Ce projet porte sur l'analyse et la modélisation UML d'un **système de gestion de l'hôtel Teranga Palace**, situé à Dakar.

L'objectif du projet est de concevoir un futur système permettant d'automatiser la gestion des clients, des chambres, des réservations, des séjours et des paiements, tout en réduisant les risques liés à la gestion manuelle, notamment les doubles réservations et les erreurs de facturation.

La méthodologie **UML (Unified Modeling Language)** a été utilisée pour analyser les besoins et modéliser la structure ainsi que le comportement du futur système.

## Objectifs du projet

Le système proposé doit notamment permettre de :

* gérer les informations des clients ;
* gérer les chambres et leur disponibilité ;
* gérer les réservations ;
* gérer les séjours ;
* gérer les paiements et les factures ;
* consulter les statistiques de l'hôtel ;
* produire des rapports périodiques.

## Analyse des besoins

### Besoins fonctionnels

Le système doit permettre :

* l'enregistrement et la modification des informations des clients ;
* la consultation des informations et de l'historique des séjours ;
* l'ajout et la modification des chambres ;
* la consultation des chambres disponibles et occupées ;
* la gestion des réservations ;
* l'enregistrement des arrivées et des départs ;
* le calcul automatique de la durée du séjour ;
* le calcul du montant total à payer ;
* l'enregistrement et la consultation des paiements ;
* la génération des factures ;
* l'impression des reçus ;
* la consultation du taux d'occupation ;
* la consultation des revenus générés ;
* la génération de rapports périodiques.

### Besoins non fonctionnels

Le système doit également prendre en compte :

* **Accessibilité** : application accessible via un navigateur web ;
* **Sécurité** : protection des données des clients et des paiements ;
* **Authentification** : gestion des accès selon les rôles ;
* **Performance** : temps de réponse rapide, même avec plusieurs utilisateurs ;
* **Disponibilité / temps réel** : mise à jour des données de disponibilité des chambres ;
* **Fiabilité** : calcul automatique et exact des durées et des montants.

## Acteurs du système

Le système comporte trois acteurs principaux :

* **Client**
* **Réceptionniste**
* **Gestionnaire**

Un acteur générique **Utilisateur** est également utilisé. Les trois acteurs principaux sont spécialisés à partir de cet acteur générique et doivent s'authentifier pour accéder au système.

## Modélisation UML

Le projet comprend plusieurs diagrammes UML permettant de représenter les différents aspects du système.

### Diagramme de contexte

Il permet d'identifier le système étudié ainsi que ses interactions avec les acteurs internes et externes.

**Système étudié :** Système de Gestion de l'Hôtel Teranga Palace.

**Acteurs internes :**

* Réceptionniste
* Gestionnaire

**Acteur externe :**

* Client

### Diagramme de packages

Le système est organisé autour de plusieurs domaines fonctionnels :

* Gestion des clients
* Gestion des chambres
* Gestion des réservations
* Gestion des séjours
* Gestion des paiements
* Gestion des statistiques

### Diagramme de cas d'utilisation

Les principaux cas d'utilisation comprennent notamment :

* S'authentifier
* Enregistrer un nouveau client
* Effectuer une réservation
* Modifier une réservation
* Annuler une réservation
* Consulter les réservations
* Gérer les informations des clients
* Gérer les chambres
* Enregistrer l'arrivée et le départ d'un client
* Calculer la durée du séjour
* Calculer le montant total à payer
* Enregistrer un paiement
* Générer une facture
* Imprimer un reçu
* Consulter les statistiques
* Générer des rapports périodiques

Le projet présente également les relations UML **`include`**, **`extend`** et les relations de généralisation entre les acteurs.

### Description textuelle d'un cas d'utilisation

Une description détaillée du cas d'utilisation **« Effectuer une réservation »** est réalisée.

Le scénario décrit notamment :

1. La vérification de la disponibilité d'une chambre ;
2. La sélection d'une chambre ;
3. La saisie des dates d'arrivée et de départ ;
4. Le calcul de la durée du séjour ;
5. Le calcul du montant total ;
6. Le paiement d'un acompte de 50 % ;
7. L'enregistrement de la réservation ;
8. La génération d'une facture ;
9. L'envoi d'une confirmation au client.

Des scénarios alternatifs et d'exception sont également étudiés.

### Diagramme de classes

Les principales classes métier identifiées sont :

* `Client`
* `Chambre`
* `Réservation`
* `Séjour`
* `Paiement`
* `Facture`

Les associations et cardinalités entre ces classes sont également définies dans le projet.

### Diagramme de séquence

Le diagramme de séquence modélise le scénario :

**« Réserver une chambre »**

Il permet de représenter le déroulement des interactions liées au processus de réservation.

### Diagramme d'activité

Le diagramme d'activité représente le processus :

**« Arrivée d'un client à l'hôtel »**

Il permet de modéliser les différentes étapes du processus d'arrivée.

## Améliorations proposées

Le projet propose trois fonctionnalités pouvant être ajoutées dans une future version du système :

### 1. Auto check-in via QR code

Le client pourrait scanner un QR code reçu lors de la confirmation de sa réservation afin de faciliter son arrivée à l'hôtel.

### 2. Programme de fidélité

L'historique des séjours pourrait être utilisé afin de proposer des réductions ou des avantages aux clients réguliers.

### 3. Module d'avis client

Après le départ d'un client, le système pourrait permettre de recueillir son avis sur son séjour afin d'identifier les points d'amélioration.

## Documentation

Le rapport complet de l'analyse et de la modélisation UML est disponible dans ce repository :

**[Consulter le rapport PDF](./Rapport-uml-systeme-gestion-hotel.pdf)**

## Auteur

**Victoria Grace MANOMAMBOUIS**

Projet réalisé dans le cadre du module **UML** .
