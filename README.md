# Lab 6 : Programmation Mobile - Architecture MVC & Listes

Ce projet est la réalisation du **Lab 6** de programmation Android (Java). 
L'objectif de cette application est de démontrer la mise en place d'une architecture logicielle professionnelle et la manipulation de composants d'interface dynamiques.

## Compétences Techniques Validées

* **Architecture Structurée :** Organisation stricte du projet en packages logiques (`classes`, `dao`, `service`, `adapter`, `ui`).
* **Modèle Orienté Objet :** Création d'entités métiers avec encapsulation et génération d'identifiants uniques (auto-incrément).
* **Motif DAO (Data Access Object) :** Utilisation d'une interface générique pour les opérations CRUD et implémentation via un `Service` utilisant le design pattern **Singleton**.
* **Composants d'Interface Dynamiques :** Implémentation experte d'une `ListView` couplée à un **Adapter personnalisé** (`BaseAdapter`) pour relier dynamiquement les données au layout XML (`row_layout`).
* **Passage de Contexte :** Navigation fluide entre les activités (Vue Liste vers Vue Détail) avec transmission d'identifiants via les `Intents` (`putExtra`).
* **Gestion du Cycle de Vie :** Mise en œuvre d'un écran de démarrage (`Splash Screen`) géré de manière asynchrone via un `Thread` avec destruction de l'activité (`finish()`) pour empêcher le retour en arrière.

## 📹 Démonstration Vidéo
*Aperçu du Splash Screen, du défilement de la liste personnalisée et du passage des données vers l'écran de détail :*


https://github.com/user-attachments/assets/3c142530-0d0f-4330-b52c-2457e47a8e7a

