# Les Objectifs
3.1) La plateforme web :
#1	Connexion via identifiant unique	Interface de login afin de sécuriser la plateforme web.
#2	Liste des projets	Liste contenant tous les projets en cours ainsi que leurs fiches détaillées (Sous-étapes)
#3	Filtrage des projets	Possibilité de trier les projets en fonction de certains critères (Payement effectué, Type de site web …)
#4	Système d’actualités	Liste des modifications des employés dans les projets. Un employé pourra épingler la modification qu’il vient d’effectuer.
#5	Preview de l’avancement de chaque projet	Logo/Lien cliquable redirigent vers le site du projet en question afin de savoir l’état d’avancement du site web.
#6	Liste des « mini-projets »	Liste contenant tous les « mini-projets » ainsi que leurs fiches détaillées.
#7	Liste des projets terminés	Liste contenant tous les projets terminés ainsi que les données importantes liées à celui-ci.
#8	Exportation en PDF	Possibilité d’exporter un projet en PDF afin d’envoyer les états d’avancement au client et/ou au sein même de l’entreprise.
3.2) La base de données :
#1	User	IdUser | Nom | Prénom | Email | Mot de passe | Profession 
#2	Projet	IdProjet | BNI | Date de vente | Entreprise | Copyrighter | Type de site web | Pourcentage Facturation | Etat étape 1 | Etat étape 2 | Etat étape 3 | Deadline | Lien Preview | Commentaires
#3	Sous-Etapes	IdProjet | IdSousEtapes | Etat de chacune des sous-étapes ( + règles)
#4	Mini-Projet	IdProjet | Résumé | Statut | Employé | Deadline | Commentaires
#5	Gestion des pop-up	Id Projet | Entreprise | Date de début | Date de fin | Etat | Graphisme | Adwords | Lien du site | Commentaires
#6	Projet Vidéo	Id Projet | Entreprise | Contact | Téléphone contact | Email contact | Lien du site | Travail | Chef du projet | Délai

