
### Certaines éditions de skiFFS comme par exemple l'analyse des performances d'une manche avec temps intermédiaires nécessitent de charger ces développements pour fonctionner. Une version en anglais est également livré pour certaines.

### Dernières versions des scripts et développements spécifiques au Ski Alpin

Les mises à jour des scripts interviennent indépendamment de celles de skiFFS. Les dernières versions sont regroupées dans un fichier appelé : UpdateScriptUtf8.zip. 

**Ils sont compatibles Windows, Mac et Linux.**

**1. Installation manuelle**

* a) **A partir de la version 8.1 de skiFFS**, vous pouvez mettre à jour en une seule opération la totalité des scripts. Aller dans les "Outils" puis en cliquant sur Mise à jour suppléments alpins (Philippe Guérindon) tout se fait alors automatiquement.

* b) avec une version plus ancienne de skiFFS :

      1.  vous pouvez télécharger le fichier zippé en cliquant sur le lien ci-dessous : 
> [UpdateScriptUtf8.zip](https://www.agil.fr/bta_alpin/UpdateScriptUtf8.zip)

      2.  Une fois téléchargé, il faut en extraire le contenu à la racine de skiFFS.
Les nouveaux fichiers plus récent écraseront les anciens dans différents répertoires.
Une fois cette opération terminée, vous serez à jour pour la totalité des développements spécifiques pour le ski alpin.

**2. Détection automatique d'une version plus récente (à partir de la version 5.0i de skiFFS)**

* Au lancement de chaque script, si vous être connecté à Internet, l'existence d'une version plus récente pourra vous sera notifiée et vous sera proposée au téléchargement. Dans ce cas, la mise à jour des scripts se fait automatiquement.
> La mise à jour d'un script entraîne la mise à jour de tous les autres de façon concomitante.

**_N.B. Si pour une raison ou une autre, l'installation automatique ne fonctionnait pas, vous pourriez toujours faire la mise à jour manuellement en procédant comme indiqué au début._**

***

### Liste des développements inclus (nécessitent le fichier ./edition/functionPG.lua) :
1. Matrices de calcul des résultats d'un circuit avec analyse des performances pour les entrées en pôle
   * [Matrice_aide.pdf](https://github.com/agilsport/ski/files/10294093/Matrice_aide.pdf)
   * Un export en csv des "Données Complètes" compatible avec toutes les plateformes permet l'utilisation d'un autre outil Excel :
     Matrices_par_equipe.xlsm. Il permet de combiner une matrice Dames et une Hommes pour faire un classement combiné avec quota et sans quota
2. Edition des deux pages du formulaire d'inscription en FIS avec gestion des officiels (à l'usage des responsables des inscriptions à l'étranger) 
3. Calcul d'un temps manuel avec reprise des données existantes du chronométrage.
4. Tirage des dossards en ligne sur le site de la FIS (courses FIS et Coupes d'Europe : gestion de tous les particularismes) - Script multilingue
   * [LiveDrawHelp_fr.pdf - version française](http://www.agil.fr/bta_alpin/tuto/LiveDrawHelp_fr.pdf)
   * [LiveDrawHelp_en.pdf - English version](http://www.agil.fr/bta_alpin/tuto/LiveDrawHelp_en.pdf)
5. Scénario de tirage des dossards et des rangs de départ avec options de tirage (avec back office)
6. Scénario de tirage au sort spécifique aux courses Esprit Racing (avec back office)
7. Gestion du Kandahar Junior (pour les Houches)
8. Construction et édition des Listes ministérielles haut-niveau (avec back office)
9. Tirage des dossards selon le RIS (double tirage du BIBO)
10. Edition du Timing Report pour la FIS (à reprendre par le logiciel FIS)
11. Edition des performances sur une manche avec gestion des secteurs (Idem WC)
12. Gestion des regroupements de coureurs
13. Gestion des éditions alpines
14. Gestion des Quotas en FIS soit à partir d'une course (base locale ou web FFS) soit comme une calculette. Ce développement est réservé aux gestionnaires des circuits nationaux.
     * [Fonctionnement du script de calcul des quotas en FIS](http://www.agil.fr/bta_alpin/Outils_de_calculs_de_Quota_en_FIS.pdf)
15. Double tirage des dossards pour des courses internationales jeunes U14 et U16 avec des groupes de tirage devant chacun être tirés au sort à la mêlée  
     * [Présentation du tirage des dossards pour les courses internationales jeunes](http://www.agil.fr/bta_alpin/Double_tirage_des_dossards_pour_les_courses_internationales_jeunes.pdf)
## Calculatrice horaire téléchargeable (fichier exécutable Windows, programme écrit en Pascal)
> [Calculatrice.exe](http://www.agil.fr/bta_alpin/BTN/Calculatrice.exe) 
## Outil de calcul d'un temps manuel (fichier Excel avec macros)
Il a été conçu pour répondre aux besoins des DT FIS et il est téléchargeable sur le site de la FIS.

> [EET-calculator-made-by-FFS-V4.xlsm](https://assets.fis-ski.com/f/252177/x/44f7ef561d/eet-calculator-made-by-ffs-v4.xlsm) 

**Ce fichier excel ne fonctionne qu'avec Excel 64 bits**.

si le lien venait à être brisé, le fichier se trouve au milieu de la page Timing and Data dans la rubrique Alpine : 

https://www.fis-ski.com/en/inside-fis/document-library/timing-data

## Application de calcul d'un temps manuel (exécutable pour Windows 64 bits et Windows 32 bits, fonctionnera à terme sur Android (si j'ai le courage...)
La version livrée en standard est la 1.3.2 mais l'application détectera automatiquement l'existence d'une version plus récente.

Application multilingue français, anglais et allemand
> [ETT_calculator_install_1.3.2.exe](http://agilsport.fr/bta_alpin/EET_Calculator_install_1.3.2.exe) 

## J'ai également développé une web application qui tourne sur https://pg-chrono.fr

* Elle marche sur toutes les plateformes et smartphones à condition d'avoir une connexion Internet
* Elle permet le calcul d'un EET et dispose d'une calculatrice horaire
* Les logiciels de chronométrages compatibles (ayant implémentés le protocole d'échange que j'ai défini) peuvent envoyer leurs impulsions au moteur et remplir la grille de calcul . 
* si un système B a toutes les impulsions, il peut les envoyer et elles seront vues comme des "temps manuels"

### Une édition complémentaire de skiFFS permet l'utilisation transparente du moteur en ligne à la fois pour l'envoi des données du système A et éventuellement celles du système B qui seront alors considérées comme des "saisies manuelles". 

**Cette édition peut être lancée tout en restant dans la fenêtre de chronométrage.**

[Voir mon Github](https://github.com/pguerindon/EET_calculator)
