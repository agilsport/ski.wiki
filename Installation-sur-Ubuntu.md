# Installation sur Ubuntu, Debian ...
Si vous voulez installer skiFFS sur la distribution Ubuntu de Linux par exemple, c'est que vous maîtrisez assez bien les commandes via le terminal.

Vous allez devoir installer les éléments suivants de préférence dans l'ordre.
1. Installation de MariaDB : C'est le système de base de données préconisé ici mais vous pouvez en choisir un autre.
2. Installation de Apache : l'installation d'un serveur web vous permettra d'afficher des pages web sur votre localhost. Apache (apache2) est préconisé mais n'est pas le seul choix possible.
3. Installation de PHP : ce sera indispensable si vous voulez par exemple afficher le chronométrage en direct sur un écran déporté.
4. Installation de phpMyAdmin : cette installation bien que non indispensable est fortement recommandée afin de pouvoir administrer la base de données.

En détail, les tutoriels de digitalocean.com sont clairs et parfaitement détaillés. Vous pouvez les suivre même si votre distribution de Linux n'est pas la version 20.04. de Ubuntu laquelle est la dernière version LTS (long time support) stable.

### Etape 1 : Installation de MariaDB 
- Tutoriel : https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-20-04-quickstart-fr

### Etape 2 : Installation de Apache 
 - Tutoriel : https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04-fr

### Etape 3 : Installation de PHP
 - Tutoriel : https://www.digitalocean.com/community/tutorials/how-to-install-php-8-1-and-set-up-a-local-development-environment-on-ubuntu-22-04
 - en français : https://fr.linuxcapable.com/comment-installer-php-8-1-sur-ubuntu-20-04/

### Etape 4 : Installation de phpMyAdmin
 - Tutoriel : https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-20-04-fr

### Etape 5 : Installation de la libraire libwebsockets
 - sudo apt install libwebsockets-dev

### Etape 6 : Installation du logiciel skiESF
 - Télécharger : https://www.agil.fr/autoUpdate/ubuntu/skiesfInstaller.run
 - Rendre le skiESF_Installer.run éxécutable : chmod +x skiESF_Installer.run et le lancer 
 - dans le dossier /opt/skiESF cliquer sur skiESF

### Etape 6 : Installation du logiciel skiFFS
 - Télécharger : https://www.agil.fr/autoUpdate/ubuntu/skiFFS.deb
 - Lancer l'installation : sudo dpkg -i ./skiFFS.deb
 (le logiciel s'installe dans le dossier /opt/skiFFS et un icone skiFFS est crée sur le bureau)




