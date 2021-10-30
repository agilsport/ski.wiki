Le but est d'avoir sur x ordinateurs, la même fenêtre de chronométrage ...
- permet de partager le travail : le premier PC gère le départ et l'arrivée, le deuxième les inter par exemple ...
- permet de faire de la formation (et de corriger sur le deuxième pc les erreurs du chronométreur en formation)
- permet de protéger le pc principal en activant les périphériques de live, d'affichage sur les autres pc 

Pour réaliser cela il faut :

1) Partager la base de données (cf wiki sur le Partage de la base de données MySQL)

2) Activer le "Réseau" pour que les informations entre PC se transmettent en temps réel.

Il y a 1 Serveur et x Clients : 
- sur le Serveur : cocher Serveur de Notification en indiquant votre IP et le Port (
- sur le ou les Client(s) : cocher Client de Notification avec IP et Port et "Uniquement les notifications d'impulsions"

Dans la barre de status du PC serveur le nombre de Clients s'affiche. 
exemple 9000/2 (Sur le port 9000 2 Clients ...)


