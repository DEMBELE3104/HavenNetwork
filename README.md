README — HAVEN Network
🔹 Description

HAVEN Network est une plateforme communautaire locale qui tourne en mode hors-ligne sur un Raspberry Pi transformé en hotspot Wi-Fi.
Les utilisateurs se connectent directement au réseau Wi-Fi émis par le Raspberry et accèdent au hub depuis leur téléphone ou ordinateur, sans avoir besoin d’Internet.

L’application permet :

de publier et consulter des messages (besoins, ressources, informations)

de discuter via un chat local en temps réel

de gérer un inventaire partagé

de partager des fichiers entre membres

de suivre des statistiques via un tableau de bord

🔹 Fonctionnalités principales

Diffusion d’un réseau Wi-Fi privé nommé « HAVEN-Network »

Application web accessible depuis un navigateur sur l’adresse locale du Raspberry

Base de données SQLite intégrée pour stocker messages, inventaire, fichiers et discussions

Utilisation entièrement hors connexion

Interface simple, responsive et adaptée aux téléphones

🔹 Prérequis

Un Raspberry Pi (modèle avec Wi-Fi intégré recommandé)

Raspberry Pi OS installé

Les services nécessaires pour le Wi-Fi et le serveur (hostapd, dnsmasq, Flask, SQLite)

Un accès au Raspberry pour lancer les scripts d’installation et de démarrage

🔹 Installation

Copier le projet sur le Raspberry Pi.

Initialiser la base de données avec des données de démonstration.

Lancer le serveur Flask pour démarrer l’application.

🔹 Gestion du Wi-Fi

Deux scripts sont fournis pour simplifier la configuration du Raspberry :

Réinitialiser le Wi-Fi : permet de revenir à une configuration normale si besoin.

Créer le hotspot : configure le Raspberry en point d’accès local avec un mot de passe simple.

Une fois le hotspot activé, il suffit de connecter un téléphone ou un ordinateur au réseau « HAVEN-Network », puis d’ouvrir l’application depuis un navigateur en entrant l’adresse du Raspberry.

🔹 Structure du projet

Backend Flask : gère l’API et la base de données.

Frontend HTML, CSS, JS : interface utilisateur avec tableau de bord, chat, inventaire et partage de fichiers.

Base SQLite : stockage local et persistant.

Répertoire uploads : pour les fichiers partagés.

Scripts : un pour activer le hotspot, un autre pour réinitialiser le Wi-Fi.

🔹 Utilisation

Activer le hotspot depuis le Raspberry.

Connecter un appareil (smartphone ou ordinateur) au réseau Wi-Fi « HAVEN-Network ».

Ouvrir un navigateur web et accéder à l’adresse locale affichée par le Raspberry.

Profiter des fonctionnalités : publier un message, discuter dans le chat, partager un fichier ou ajouter une ressource dans l’inventaire.

🔹 Améliorations futures

Mise en réseau de plusieurs Raspberry Pi en mode maillage.

Ajout d’un système d’authentification avec identifiants.

Création d’une application mobile dédiée.
