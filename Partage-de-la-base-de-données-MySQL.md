skiFFS et skiESF utilisent la base MySQL ou MariaDB .

Ces bases de données sont conçues pour être partagées par plusieurs process et donc par plusieurs ordinateurs.
Dans beaucoup de cas de figures c'est bien plus confortable de pouvoir travailler ainsi.

L'information sur la base à utilisée se trouve dans le fichier de configuration skiFFS.xml (ou skiESF.xml)

1) Ouvrir le fichier de configuration avec votre éditeur de texte préféré (notepad++ par exemple)

2) Repérer la balise &lt;database&gt;

3) Rajouter une ligne du style
  &lt;base_partage engine="mysql" server="192.168.1.10" db="ski" user="root" pwd="" /&gt;
avec :
- engine : mysql (ou sqlserver ou sqlite) : Moteur de Base de Données
- server : Nom ou Adresse IP du serveur
- db : Nom de la Base (ski)
- user : Utilisateur
- pwd : Mot de passe

4) Au prochain démarrage du programme l'entrée "base_partage" sera proposée 

## Remarques 
- il est quelquefois nécessaire de configurer le pare feu ... (port 3306 MySQL)
- il est parfois nécessaire de passer le script SQL suivant pour forcer le MySQL

` ititit
ititit
`
use mysql;<br>
GRANT ALL ON *.* TO 'root'@localhost;<br>
update user set host='%' where User= 'root';<br>
FLUSH PRIVILEGES;<br>


 


  



