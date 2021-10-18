skiFFS et skiESF utilisent la base MySQL ou MariaDB .

Ces bases de données sont conçues pour être partagée par plusieurs process et donc par plusieurs ordinateurs.
Dans beaucoup de cas de figures c'est bien plus confortable de pouvoir travailler ainsi.

L'information sur la base à utilisée se trouve dans le fichier de configuration skiFFS.xml (ou skiESF.xml)

1) Ouvrir le fichier de configuration avec votre éditeur de texte préféré (notepad++ par exemple)

2) Repérer la balise &lt;database&gt;

3) Rajouter une ligne du style
  &lt;base_client engine="mysql" server="192.168.10.140" db="ski" user="root" pwd=""/ &gt;
  



