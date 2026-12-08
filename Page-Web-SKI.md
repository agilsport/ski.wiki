### 2026/12/08: Live Ski (Saison 2027) : Live et Affichage TV : Version 2.1
- Téléchargement : [https://www.agil.fr/download/live_ski_v21.exe](https://www.agil.fr/download/live_ski_v21.exe)
- utilisation du périphérique ws_live.lua en mode interne
- Tout navigateur peut alors afficher ces pages :
- http://localhost/live_ski ou http://x.x.x.x/live_ski si l'adresse IP du skiESF/skiFFS est en x.x.x.x

### 2025/12/21: Live Ski (Saison 2026) : Live et Affichage TV : Version 1.1
- Téléchargement : [https://www.agil.fr/download/live_ski_v11.exe](https://www.agil.fr/download/live_ski_v11.exe)
- Tutoriel : [Tuto détaillé sur la mise en place des affichages TV (Nicolas EYNARD-MACHET)](https://www.agil.fr/download/affichage_ws_live_25_12_25.pdf)
- utilisation du périphérique ws_live.lua en mode interne
- Tout navigateur peut alors afficher ces pages :
* http://localhost/live_ski ou http://x.x.x.x/live_ski si l'adresse IP du skiESF/skiFFS est en x.x.x.x
* http://localhost/live_ski/index.php?page=tv => pour l'affichage TV Direct
- Remarques : Exemple d'automatisation avec Chrome
- `"C:\Program Files\Google\Chrome\Application\chrome.exe" --kiosk http://localhost/live_ski/index.php?page=tv` : Mode Plein Ecran direct
- `"C:\Program Files\Google\Chrome\Application\chrome.exe" --window-position=200,200 --window-size=640,480 --app=http://localhost/live_ski/index.php?page=tv`
- `"C:\Program Files\Google\Chrome\Application\chrome.exe" --start-fullscreen http://localhost/live_ski/index.php?page=tv`
 
- Matériel utile
1.  Raspberry Pi ou Android TV pour embarqué un navigateur Web et afficher en HDMI
2. Point d'accès Wifi pour faire ces affichages sans fil 
 
***

### 2025/11/14: Affichage TV (Saison précédente 2025)
- Téléchargement des Affichages TV pour skiFFS - SkiESF : [https://www.agil.fr/download/TV_ski_v10.exe](https://www.agil.fr/download/TV_ski_v10.exe)
- Place dans votre répertoire laragon/www les dossiers tv_alpin , tv_fond, tv_saut, et tv_esf (Affichage Alpi, Fond, Saut à Ski et SkiOpen
- Tout navigateur peut alors afficher ces pages : par exemple en localhost : 
* http://localhost/tv_esf => Pour les courses ESF
* http://localhost/tv_alpin => Pour les courses Alpines FFS
* http://localhost/tv_fond => Pour les courses de Fond
* (Utiliser le Périphérique tv_clubesf.lua ou tv_list_alpin.lua)

