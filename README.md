# Carnet de tables — Paris

Carte interactive des tables parisiennes distinguées aux palmarès Lebey, avec composition de parcours à pied.
Une seule page statique, pensée d'abord pour le téléphone.

> **Projet personnel et indépendant.** Cette page n'est ni éditée, ni validée, ni sponsorisée par le Guide Lebey ou ses éditeurs.
> Elle n'en reprend ni les textes, ni les notes, ni le logo, ni la charte graphique : nom, couleurs et mise en page sont propres à ce projet.

## Ce que montre la carte

91 adresses situées dans Paris intra-muros, réparties en trois familles :

| Famille | Nombre | Contenu |
|---|---|---|
| Prix & coups de cœur | 39 | meilleur bistrot de l'année, meilleures créations culinaires, coups de cœur, lauréats de l'édition 2027 |
| Grandes tables | 16 | palmarès 2024 des restaurants parisiens |
| Bistrots | 44 | palmarès 2024 des bistrots parisiens |

Une adresse peut appartenir à plusieurs familles. Chaque fiche donne l'adresse, la personne citée et la liste datée des distinctions.

**Ce n'est pas la sélection complète du guide** (210 adresses dans l'édition 2027, vendue par l'éditeur) : seules figurent ici les distinctions rendues publiques dans la presse.

## Fonctions

- Filtres par famille, par arrondissement et par nom.
- Fiche de chaque adresse, lien vers Google Maps.
- Distance et temps de marche entre chaque étape du parcours.
- Import d'une sélection personnelle, gardée sur l'appareil.
- Parcours : ajout d'étapes, réordonnancement, optimisation de l'ordre (plus proche voisin puis 2-opt), départ depuis sa position, distance et temps de marche, ouverture dans Google Maps, lien partageable (`#p=…`).
- « Parcours de 4 autour » : compose un parcours avec les trois adresses les plus proches.
- Six parcours suggérés par quartier.

## Ma sélection (adresses privées)

« À propos » → « Importer un fichier d'adresses » charge un fichier JSON d'adresses personnelles. Elles sont enregistrées dans le navigateur de l'appareil (`localStorage`), s'affichent dans une quatrième famille « Ma sélection » et ne sont ni publiées ni envoyées. « Supprimer ma sélection » les efface. Aucune donnée personnelle ne se trouve dans ce dépôt.

Format attendu, un tableau d'objets :

```json
[{ "name": "Nom", "addr": "1 rue Exemple", "arr": 11, "lat": 48.86, "lon": 2.37,
   "type": "bistrot", "note": "texte court", "url": "https://…" }]
```

`name`, `lat` et `lon` sont obligatoires. Une adresse portant le même nom qu'une adresse publique est ignorée.

## Design

Identité propre au projet, tirée du vocabulaire de la rue parisienne : bleu émail et cadre vert des plaques de rue, zinc du comptoir, moutarde pour les prix. Une seule famille de caractères, Bricolage Grotesque. La fiche d'une adresse prend la forme d'une plaque de rue ; c'est le seul élément appuyé, le reste est tenu par des filets.

## Sources des distinctions

- L'Hôtellerie Restauration — palmarès 2023 et 2024 (restaurants, bistrots, coups de cœur), meilleures créations culinaires 2023 et 2024, meilleur dessert 2022, meilleur bistrot 2021.
- Au cœur du CHR — lauréats 2023 ; « Le Guide Lebey 2027 distingue sept lauréats ».
- Saveurs, CNews — meilleur bistrot de Paris 2025.
- LesRestos.com — meilleur bistrot 2024, meilleur bistrot 2017.

Les adresses postales ont été recoupées avec OpenStreetMap, la Base Adresse Nationale et, pour quelques tables, les fiches publiques des établissements.

## Limites à connaître

- Les palmarès sont datés (2017 à l'édition 2027). Une adresse a pu changer de chef, déménager ou fermer : **vérifier avant de se déplacer**.
- L'Aube (meilleure carte des vins à Paris 2023) est signalée définitivement fermée et n'apparaît pas.
- Arrondissements corrigés par rapport à certains articles : Tosca (8e), Habile (10e), 975 (désormais 185 rue Marcadet, 18e).
- Les temps de marche sont calculés à 4,8 km/h sur la distance piétonne ; sans réponse du serveur d'itinéraires, la page affiche une estimation à vol d'oiseau majorée de 30 %.
- Sur téléphone, Google Maps peut limiter le nombre d'étapes intermédiaires d'un lien.

## Fichiers

```
index.html        page, styles et logique
data/places.js    les 91 adresses (nom, arrondissement, adresse, coordonnées, distinctions)
```

Pour ajouter une adresse, ajouter un objet dans `data/places.js` :

```js
{ "id": "mon-adresse", "name": "Mon adresse", "arr": 11, "addr": "1 rue Exemple",
  "lat": 48.86, "lon": 2.37, "type": "bistrot", "tags": ["prix"],
  "who": null, "dist": [["2026", "Intitulé de la distinction"]] }
```

`tags` accepte `prix`, `table`, `bistrot`.

## Mise en ligne

La page est statique : GitHub Pages suffit (Settings → Pages → Deploy from a branch → `main` / racine).
En local : `python3 -m http.server` dans le dossier, puis ouvrir `http://localhost:8000`.

## Crédits

Fond de carte © contributeurs OpenStreetMap (ODbL). Carte : Leaflet. Itinéraires piétons : serveur OSRM de la FOSSGIS.
Adresses : Base Adresse Nationale (Licence Ouverte). Police : Bricolage Grotesque (SIL OFL).
