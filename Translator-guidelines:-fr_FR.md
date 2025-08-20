_This page contains translator guidelines that are specific for the French translation of OpenRCT2. Because of this, this page is written in French. General translator guidelines can be found [here](https://github.com/OpenRCT2/Localisation/wiki/Translator-guidelines)._

## Termes courants

| Anglais        | Français            |
|----------------|---------------------|
| Asset          | Ressource           |
| Asset pack     | Pack de ressources  |
| Block brakes   | Freins de bloc      |
| Car            | Voiture             |
| Chain lift     | Remontée à chaîne   |
| Circuit        | Circuit             |
| Colour scheme  | Palette de couleurs |
| Excitement     | Engouement          |
| Guest          | Visiteur            |
| Intensity      | Intensité           |
| Landscape      | Paysage             |
| Map            | Carte               |
| Nausea         | Nausée              |
| Object         | Objet               |
| Path           | Allée               |
| Platform       | Quai                |
| Queue line     | File d’attente      |
| Railing        | Rambarde            |
| Reset          | Réinitialiser       |
| Ride           | Attraction          |
| Roller Coaster | Montagne russe      |
| Scenery        | Décor               |
| Staff          | Employé             |
| Station        | Station             |
| Tile           | Case                |
| Toggle         | Activer/désactiver  |
| Track          | Voie                |
| Train          | Train               |
| Vehicle        | Véhicule            |

## Ponctuation

- **Citations** : utiliser les guillemets français `«` et `»` et des espaces insécables ` `. Exemple : _« Je me sens mal »_.
- **Espaces** : utiliser une espace fine insécable ` ` devant les signes de ponctuation doubles, sauf devant le deux-points qui nécessite une espace insécable ` `. Exemples : _Trop d’entrées de parc !_, _Popularité : Inconnue_.
- **Apostrophes** : utiliser une apostrophe typographique `’`.
- **Points de suspension** : utiliser les points de suspension `…` et non trois points.
- **Tirets** : utiliser le tiret quadratin `—` pour des incises. Exemple : _Trop de modèles de circuit pour ce type — certains ne seront pas listés._

## Style

- **Longueur des messages** : pour éviter que des messages ne dépassent des fenêtres, il est possible d’utiliser des abréviations : _Fréquence sauv. auto._, ou de retourner à la ligne avec `{NEWLINE}` : _Affiche un effet d’argent animé{NEWLINE}quand les visiteurs font des achats._
- **Interface** : utiliser l’infinitif  pour les actions dans l’interface,  par exemple _Ouvrir les magasins et boutiques automatiquement_.
- **Infobulles** : utiliser l’indicatif présent dans les infobulles qui explicitent une option, par exemple _Ouvre automatiquement les magasins et boutiques après leur construction_. Utiliser l’infinitif pour les infobulles qui explicitent un bouton d’action, par exemple _Modifier le style de la surface_. Si l’infobulle ne contient qu’une seule phrase, omettre de point final. Si l’infobulle contient plusieurs phrases, utiliser un point final.
- **Adresse au joueur/à la joueuse** : utiliser la deuxième personne du pluriel de l’impératif présent pour s’adresser au joueur/à la joueuse, ou dans une fenêtre de dialogue où une action est attendue de sa part, par exemple _Sélectionnez la couleur principale_. Accorder les participes passés et adjectifs se rapportant au joueur/à la joueuse au masculin et au féminin, par exemple _Vous êtes connecté(e) au serveur._
- **Mise en forme spéciale** : les termes techniques ou expressions devant habituellement être en italique peuvent être affichés dans une police différente avec la balise `{SMALLFONT}` (retourner ensuite à la police normale avec la balise `{MEDIUMFONT}`) : _{SMALLFONT}css50.dat{MEDIUMFONT} introuvable_.
- **Majuscules** : n’utiliser des majuscules qu’en début de phrase et pour les noms propres. Accentuer les majuscules.